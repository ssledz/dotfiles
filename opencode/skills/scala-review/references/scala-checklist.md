# Scala 2.13 / Typelevel bug checklist

Concrete patterns that cause real defects. A finder that owns an angle walks its section
line by line against the diff and the full files. Every hit still needs a concrete failure
scenario before it becomes a finding — a pattern match alone is not a bug.

Reference codebase for conventions: `/Users/slawomir.sledz/git/authie/main` (circe codecs in
`modules/core/src/main/scala/com/pg/infrastructure/http/json.scala` and
`modules/core/src/main/scala/com/pg/config/json.scala`; test suites in
`modules/tests/src/main/scala/com/pg/suite/`). When the reviewed repo has its own equivalents,
its own conventions win.

## 1. Effects and evaluation

- `Future { ... }` / `Future.successful(sideEffect())` stored in a `val` or passed as an
  argument: starts eagerly, runs once, not retried by `F` retry logic.
- Side effect (logging, metrics, mutation, `System.currentTimeMillis`, `UUID.randomUUID`,
  `Random`) outside `F.delay` / `Sync[F]` — runs at construction time, not per evaluation.
- `F.pure(sideEffect())` — effect already happened.
- `IO.fromFuture(IO(future))` where `future` is a `val` created outside — not re-run on retry.
- `unsafeRunSync` / `unsafeToFuture` / `Await.result` inside library code or on a compute thread.
- Effect value built but never sequenced (result of `F[Unit]` discarded, e.g. `logger.info(...)`
  in the middle of a `for` without `_ <-`, or `.map(_ => sendF(x))` producing `F[F[Unit]]`).
- `traverse` vs `traverse_` vs `map` mix-ups that drop effects; `void` on `F[F[A]]`.

## 2. Error handling

- `handleErrorWith` / `recover` / `attempt` / `.handleError(_ => default)` that swallow all
  `Throwable`s, including fatal and programming errors, so failures become "success".
- Error turned into `None` / empty list / default value — caller cannot tell "missing" from "failed".
- `onError` / `guarantee` / `flatTap` placed so the log or cleanup does not run on the path that fails.
- `MonadError.raiseError` inside `F.delay` vs throwing — both fine, but `throw` inside `map` on
  `Future` vs `IO` behaves differently in nested `for`s.
- `Either` left values ignored (`.toOption`, `.getOrElse`, `.right.get`), `Validated` combined
  with `andThen` where accumulation was intended, or `mapN` where short-circuit was intended.
- Retry wrapping a non-idempotent operation; retry with no limit/backoff; retry that resets state.
- Error logged at ERROR on every retry iteration (noise) or not logged at all on the final failure.

## 3. Concurrency and Cats Effect

- `Ref.update` / `modify` / `getAndUpdate` whose function has side effects — may be re-run on CAS retry.
- `ref.get` followed by `ref.set` (read-modify-write race) instead of `modify`.
- `.start` without `join` / `cancel` / `background` → leaked fiber, errors lost silently.
- `Resource.allocated` without guaranteed release; `Resource.use(r => F.pure(r))` leaking the resource out of scope.
- `parTraverse` / `parSequence` over an unbounded collection → unbounded parallelism; use `parTraverseN`.
- Blocking calls (JDBC, file I/O, `Thread.sleep`, blocking client) not wrapped in `Sync[F].blocking`
  / `interruptible`; blocking on the compute pool.
- `timeout` / `race` / `timeoutTo` around uncancelable or blocking code — timeout fires but work continues.
- `uncancelable` / `bracket` misuse: acquisition not uncancelable, release that can fail and mask the original error.
- `Deferred.complete` called twice (second returns `false` in CE3 — ignored?); `Semaphore` permits not released on error.
- `Queue` unbounded where back-pressure matters; `Stream.parEvalMap` vs `parEvalMapUnordered` ordering assumptions.
- Shared mutable state (`var`, `mutable.Map`, `java.util.HashMap`) accessed from multiple fibers/actors.
- `Clock[F].realTime` vs `monotonic` — using realTime for durations, monotonic for timestamps.

## 4. Scala 2.13 collections and language traps

- `mapValues` / `filterKeys` / `.view` — lazy, re-evaluated on every access (side effects run repeatedly, stale captures).
- `groupBy`, `toSet`, `toMap`, `distinct` on maps — order lost or last-key-wins silently drops duplicates.
- `Option.get`, `.head`, `.last`, `.reduce`, `.max` on possibly empty collections; `.toInt` / `.toLong` on strings.
- `==` between unrelated types (e.g. `String == UUID`, `Long == Int` boxed, `Some(x) == x`) — compiles, always false.
- `Array` compared with `==` (reference equality); case class containing an `Array` breaks `equals`/`hashCode`.
- Integer overflow (`Int` arithmetic on ids/sums/millis), `/` on integers truncating, `BigDecimal` scale/rounding/equality (`1.0 != 1.00` in `compare` vs `equals`).
- Pattern match not exhaustive on non-sealed types; wildcard `case _` hiding a new ADT case.
- `implicit` resolution changed by a new import / new instance in scope (different `Ordering`, `Encoder`/`Decoder`, circe `Configuration`).
- Default parameter values silently used after a signature change at call sites.
- `lazy val` initialization cycles / `val` forward reference → `null` at runtime in objects/traits
  (codecs are `implicit lazy val` in a trait for this reason — a new plain `implicit val` codec
  referencing a later one may be `null`).
- `return` inside a lambda; `Try` around code that throws `NonFatal` vs fatal.

## 5. Serialization and contracts (circe, Kafka, DB)

Conventions (authie): semiauto only (`io.circe.generic.semiauto._`,
`io.circe.generic.extras.semiauto.deriveConfigured*`), no `io.circe.generic.auto._`; codecs are
`implicit lazy val` in a dedicated `json` object / `JsonCodecs` trait (mixed with
`CirceEntityDecoder with CirceEntityEncoder` for http4s), not scattered in companions; implicit
`Configuration.default.withSnakeCaseMemberNames.withDefaults` for HTTP JSON,
`Configuration.default.withDefaults` for config; newtypes via `CoercibleCodecs`
(`coercibleDecoder`/`coercibleEncoder`), refined via `CirceCodecRefined`, enums via enumeratum
`CirceEnum`.

- New field in a case class with no default and not `Option` → old payloads fail to decode.
  With `deriveConfiguredCodec` + `withDefaults` a Scala default is used when the key is missing;
  with plain `deriveCodec` / `deriveDecoder` defaults are **ignored** — field is required.
  Check which derivation (and which implicit `Configuration`) the type actually picks up.
- Wrong / shadowed implicit `Configuration`: a local `implicit val config` (e.g. a
  `withDefaults` override without snake_case inside one codec's block) or a new import changes
  member naming → `appDisplayname` vs `app_displayname`, silently missing fields
  (`Option` → `None`) instead of a decode failure.
- `deriveCodec` vs `deriveConfiguredCodec` mixed for types on the same wire format → some
  fields camelCase, some snake_case.
- Renamed/removed field → consumers on the old version break; ADT discriminator / enumeratum
  `entryName` changed; `Configuration.withDiscriminator` key or constructor-name transformation changed.
- Hand-written `Decoder` diverging from `Encoder` (no round trip): e.g. `Encoder.forProduct1("token")`
  paired with `Decoder[String].map(...)`; custom `Json.obj(...)` encoder copying the wrong field
  (`"id_token" -> t.accessToken`); key typo in a hand-written encoder.
- Lenient decoders hiding bad input: `Decoder.decodeString.map(s => X.fromStr(s).getOrElse(Default))`
  instead of `emap`/`emapTry` → unknown value silently becomes default; `.as[A].toOption` inside a
  custom `Decoder` swallowing a decoding failure; missing `ensure`/`emap` validation that the
  refined/newtype smart constructor would enforce.
- Encoder emitting `null` vs omitting the field (`Option` → `null` by default; `dropNullValues` /
  `deepDropNullValues` / `Printer.noSpaces.copy(dropNullValues = true)` changes the contract for
  clients that distinguish absent vs `null`).
- Orphan / duplicate implicit instances: a new codec for the same type in another object →
  ambiguity or a different instance picked depending on imports (`json._` vs companion).
- `CoercibleCodecs` / refined generic codecs picked up for a newtype that needs a custom shape
  (object vs bare string) — wire format changes without any codec change in the diff.
- Kafka: key changed (partitioning/ordering changes), topic name/config key changed, offset committed
  before processing completes, rebalance handling, poison record blocks the partition forever.
- Cassandra/SQL: column added in code but no migration (or vice versa), migration not idempotent,
  Flyway versioned migration edited after release (checksum mismatch), `ALLOW FILTERING`,
  consistency level, TTL changes, primary key change on existing table; MySQL vs PostgreSQL
  dialect divergence when both are supported.
- Config: key renamed in code but not in `reference.conf` / `application.conf` / helm values / config
  JSON/YAML decoded with circe-config / circe-yaml; default changed silently; duration/size units.
- HTTP/API: response shape or status code changed for existing clients; path/param renamed;
  `EntityDecoder` failure now mapped to a different status.
- Metrics/log names changed → dashboards and alerts break.

## 6. Time and identity

- `LocalDateTime` / `LocalDate.now()` without zone; `Instant` vs epoch seconds vs millis mix-ups
  (JWT `iat`/`nbf`/`exp` are epoch **seconds**).
- `isBefore` / `isAfter` boundary (inclusive vs exclusive) errors.
- Equality on entities by object instead of by id; ids of different kinds with the same type (`String`/`Long`) swapped at call sites.

## 7. Tests

Conventions (authie): ScalaTest `AnyFunSuite` via shared suites in `com.pg.suite` —
`PureTestSuite` (`ScalaCheckDrivenPropertyChecks`, `CatsEquality` so `===` uses `cats.Eq`,
implicit `IORuntime.global`), `HttpTestSuite` (`assertHttp` / `assertHttpStatus` /
`assertHttpRedirect` / `assertHttpFailure` over `HttpRoutes[IO]`, auth via `authMiddleware(user)`),
`ResourceSuite[A]` (`resources.allocated` in `beforeAll`, tests inside `withResources { xa => ... }`),
`DatabaseSuite` + `MysqlSuite` / `PostgresSQLSuite` (testcontainers `ForAllTestContainer`, runs
migrations). IO tests wrapped in `IOAssertion { ... }` (runs `unsafeRunSync`). Repository specs:
`abstract class AbstractXRepositorySpec extends ResourceSuite[Transactor[IO]]` + one concrete
subclass per DB in `modules/it-tests`. Data from ScalaCheck `arbitraries` / `generators`
(`forAll(MinSuccessful(n)) { (a: A, b: A) => ... }`). Fakes are in-memory implementations
(`InMemoryXRepository`, `TestUserService` in `fixtures`), not mocking libraries. JSON codec specs
(`*JsonCodecSpec`) decode a literal JSON string with `io.circe.parser.decode[A]` and
`match { case Left(e) => fail(e); case Right(a) => assert(...) }`.

- Test asserts on a stub's return value instead of the code under test.
- `IO` in a test never run: the `IO[Assertion]` is not wrapped in `IOAssertion { ... }` (or
  otherwise run) — test body builds the effect and passes vacuously. Also `assertHttp(...)` result
  discarded instead of being the last expression inside `IOAssertion`.
- `IOAssertion` discards the value (`ioa.void`) — assertions must be inside the `IO` (in `yield` /
  `map`), not computed on a value that is never inspected; a `fail(...)` in an un-sequenced
  branch does nothing.
- `shouldBe` / `assert` on an `IO` / `F` value instead of its result; assertions inside `foreach`
  over an empty collection.
- `===` uses `cats.Eq` (via `CatsEquality`); falling back to `Eq.fromUniversalEquals` is fine for
  case classes but wrong for types with custom equality (e.g. `Array`, `BigDecimal` scale).
- `assertHttp` compares `json.dropNullValues` — a test cannot detect `null` vs absent field changes;
  explicit-null contract changes need their own assertion.
- New / changed circe codec with no `*JsonCodecSpec` decoding a real (old-format) payload, or only
  an encode→decode round trip (passes even when the wire format changed). Backward-compat tests
  need a literal JSON fixture.
- Fixture JSON / expected strings updated together with the code so the test proves nothing about
  backward compatibility.
- New repository method tested only against one DB (`MysqlSuite` or `PostgresSQLSuite`) — add it
  to the `Abstract*RepositorySpec` so both concrete specs run it; SQL dialect bug hides otherwise.
- Property test with `MinSuccessful(1)` or a generator that never produces the edge case the diff
  handles (empty list, `None`, upper-case id, boundary time) — new branch never exercised.
- In-memory fake (`InMemory*`) diverging from the live implementation (case sensitivity, ordering,
  uniqueness) so route/service tests pass while production fails.
- Stubs that accept anything so the new branch is never exercised; the changed behaviour has no test at all.
- Shared state across tests in a `ResourceSuite` (same DB, no `cleanTable`) making results
  order-dependent; `forAll` reusing ids that collide across iterations.
