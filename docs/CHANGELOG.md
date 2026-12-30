# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Table of contents

- [[Unreleased]](#unreleased)
- [[1.7.2] - 2026-12-15](#172---2026-12-15)
- [[1.7.1] - 2026-12-13](#171---2026-12-13)
- [[1.7.0] - 2026-11-19](#170---2026-11-19)
- [[1.6.2] - 2026-11-12](#162---2026-11-12)
- [[1.6.1] - 2026-11-12](#161---2026-11-12)
- [[1.6.0] - 2026-11-12](#160---2026-11-12)
- [[1.5.0] - 2026-11-11](#150---2026-11-11)
- [[1.4.1] - 2026-11-10](#141---2026-11-10)
- [[1.4.0] - 2026-10-28](#140---2026-10-28)
- [[1.3.0] - 2026-10-27](#130---2026-10-27)
- [[1.2.4] - 2026-10-21](#124---2026-10-21)
- [[1.2.3] - 2026-10-13](#123---2026-10-13)
- [[1.2.2] - 2026-10-13](#122---2026-10-13)
- [[1.2.1] - 2026-10-13](#121---2026-10-13)
- [[1.2.0] - 2026-10-13](#120---2026-10-13)
- [[1.1.2] - 2026-10-13](#112---2026-10-13)
- [[1.1.1] - 2026-10-09](#111---2026-10-09)
- [[1.1.0] - 2026-09-28](#110---2026-09-28)
- [[1.0.49] - 2026-09-27](#1049---2026-09-27)
- [[1.0.48] - 2026-09-25](#1048---2026-09-25)
- [[1.0.47] - 2026-09-24](#1047---2026-09-24)
- [[1.0.46] - 2026-08-24](#1046---2026-08-24)
- [[1.0.45] - 2026-08-19](#1045---2026-08-19)
- [[1.0.44] - 2026-08-18](#1044---2026-08-18)
- [[1.0.43] - 2026-08-18](#1043---2026-08-18)
- [[1.0.42] - 2026-08-10](#1042---2026-08-10)
- [[1.0.41] - 2026-08-01](#1041---2026-08-01)
- [[1.0.40] - 2026-08-01](#1040---2026-08-01)
- [[1.0.39] - 2026-07-29](#1039---2026-07-29)
- [[1.0.38] - 2026-07-29](#1038---2026-07-29)
- [[1.0.37] - 2026-07-29](#1037---2026-07-29)
- [[1.0.36] - 2026-07-29](#1036---2026-07-29)
- [[1.0.35] - 2026-07-28](#1035---2026-07-28)
- [[1.0.34] - 2026-07-27](#1034---2026-07-27)
- [[1.0.33] - 2026-07-27](#1033---2026-07-27)
- [[1.0.32] - 2026-07-23](#1032---2026-07-23)
- [[1.0.31] - 2026-07-23](#1031---2026-07-23)
- [[1.0.30] - 2026-07-23](#1030---2026-07-23)
- [[1.0.29] - 2026-07-22](#1029---2026-07-22)
- [[1.0.28] - 2026-07-22](#1028---2026-07-22)
- [[1.0.27] - 2026-07-16](#1027---2026-07-16)
- [[1.0.26] - 2026-07-15](#1026---2026-07-15)
- [[1.0.25] - 2026-07-15](#1025---2026-07-15)
- [[1.0.24] - 2026-07-15](#1024---2026-07-15)
- [[1.0.23] - 2026-07-14](#1023---2026-07-14)
- [[1.0.22] - 2026-06-13](#1022---2026-06-13)
- [[1.0.21] - 2026-06-11](#1021---2026-06-11)
- [[1.0.20] - 2026-06-10](#1020---2026-06-10)
- [[1.0.19] - 2026-06-10](#1019---2026-06-10)
- [[1.0.18] - 2026-05-07](#1018---2026-05-07)
- [[1.0.17] - 2026-03-25](#1017---2026-03-25)
- [[1.0.16] - 2026-03-24](#1016---2026-03-24)
- [[1.0.15] - 2026-03-16](#1015---2026-03-16)
- [[1.0.14] - 2026-02-22](#1014---2026-02-22)
- [[1.0.13] - 2026-02-21](#1013---2026-02-21)
- [[1.0.12] - 2026-02-16](#1012---2026-02-16)
- [[1.0.11] - 2026-02-17](#1011---2026-02-17)
- [[1.0.10] - 2026-02-17](#1010---2026-02-17)
- [[1.0.9] - 2026-02-16](#109---2026-02-16)
- [[1.0.8] - 2026-02-17](#108---2026-02-17)
- [[1.0.7] - 2026-02-16](#107---2026-02-16)
- [[1.0.6] - 2026-02-17](#106---2026-02-17)
- [[1.0.5] - 2026-02-16](#105---2026-02-16)
- [[1.0.4] - 2026-02-04](#104---2026-02-04)
- [[1.0.3] - 2026-02-04](#103---2026-02-04)
- [[1.0.2] - 2026-01-27](#102---2026-01-27)
- [[1.0.1] - 2026-01-27](#101---2026-01-27)
- [[1.0.0] - 2026-01-24](#100---2026-01-24)
- [[0.0.29] - 2026-01-24](#0029---2026-01-24)
- [[0.0.28] - 2026-01-23](#0028---2026-01-23)
- [[0.0.27] - 2026-01-21](#0027---2026-01-21)
- [[0.0.26] - 2026-01-21](#0026---2026-01-21)
- [[0.0.25] - 2026-01-21](#0025---2026-01-21)
- [[0.0.24] - 2026-01-21](#0024---2026-01-21)
- [[0.0.23] - 2026-01-21](#0023---2026-01-21)
- [[0.0.22] - 2026-01-21](#0022---2026-01-21)
- [[0.0.21] - 2026-01-21](#0021---2026-01-21)
- [[0.0.20] - 2026-01-20](#0020---2026-01-20)
- [[0.0.19] - 2026-01-20](#0019---2026-01-20)
- [[0.0.18] - 2026-01-20](#0018---2026-01-20)
- [[0.0.17] - 2026-01-20](#0017---2026-01-20)
- [[0.0.16] - 2026-01-20](#0016---2026-01-20)
- [[0.0.15] - 2026-01-20](#0015---2026-01-20)
- [[0.0.14] - 2026-01-20](#0014---2026-01-20)
- [[0.0.13] - 2026-01-19](#0013---2026-01-19)
- [[0.0.12] - 2026-01-19](#0012---2026-01-19)
- [[0.0.11] - 2026-01-19](#0011---2026-01-19)
- [[0.0.10] - 2026-01-19](#0010---2026-01-19)
- [[0.0.9] - 2026-01-19](#009---2026-01-19)
- [[0.0.8] - 2026-01-19](#008---2026-01-19)
- [[0.0.7] - 2026-01-19](#007---2026-01-19)
- [[0.0.6] - 2026-01-19](#006---2026-01-19)
- [[0.0.5] - 2026-01-19](#005---2026-01-19)
- [[0.0.4] - 2026-01-19](#004---2026-01-19)
- [[0.0.3] - 2026-01-19](#003---2026-01-19)
- [[0.0.2] - 2026-01-19](#002---2026-01-19)
- [[0.0.1] - 2026-01-19](#001---2026-01-19)

## [Unreleased]

## [1.7.2] - 2026-12-15

### Fixed

- The plugin locator (`AnonymizeServiceLocatorPass`) no longer registers deprecated services or deprecated aliases, nor services tagged `controller.service_arguments`. The duck-typed rule (public `generate()` or `__invoke()`) picked up the deprecated framework `RedirectController` and `TemplateController`, so Symfony 8.2 reported deprecations when the locator was injected into `nowo_anonymize.faker_factory` and `AnonymizeService`.

## [1.7.1] - 2026-12-13

### Changed

- Dependency updates (2026-12) and the code/test fixes the new tool versions require; no runtime change.
- PHP 8.6 and Symfony 8.2 support in CI (both stable, no allowed failures): `composer.json` allows PHP below 8.7 (was below 8.6) and a forward-compatibility workflow runs the suite on PHP 8.6 and on Symfony 8.2.
- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone and the pages use the shell page headers and section cards. Demo only, no bundle change.
- Demo: aligned with UiKit. The Bootstrap leftovers (`small`, `mt-2`, `d-block`) are gone (UiKit `nowo-ui-code-block` and a muted note); UiKit's `app_shell` (aside menu) stays.
- Requires `nowo-tech/transaction-doctrine` ^1.8.1 (fixes GHSA-9wh3-m3m5-jffx and GHSA-65w2-9r4h-848g).

### Fixed

- Demo: a from-scratch bring-up (`make up` / `make setup` on empty volumes) works and can be repeated. The MySQL and PostgreSQL containers no longer mount the stale schema dumps `demo/docker/init/*/init.sql` (removed; they pre-created 9 tables and lacked `notifications` etc.), so `doctrine:schema:create` failed with "table already exists" and the PostgreSQL fixture load failed with `relation "notifications" does not exist`. The Makefile (`setup`, `db-reset`) now uses `doctrine:schema:update --force`, which is idempotent, and the fixtures create all data.
- Demo: Symfony 8.2.

## [1.7.0] - 2026-11-19

### Documentation

- Spec Kit baseline: `code-inventory.md` maps all 95 `src/` files again (10 files added in 1.5–1.6 were missing: metadata provider, `AnonymizeTarget`, row SPI, worker boundary listener) and `spec.md` gains `FR-META-001` and `FR-WORKER-001` (REQ-SPECKIT-001/003).

### Added

- `docs/CONCURRENCY.md` (REQ-RUNTIME-003): the write paths, how a chunk is written, the console conflict answer, the host options (lock timeouts, `--batch-size`) and the residual risks. In short: run the command while the application does not write.
- Two-connection race tests (`tests/Integration/Concurrency`, group `database`) and the CI jobs "Load readiness" (MySQL 8.4, MariaDB 11.4 and PostgreSQL 16, on DBAL 4 and DBAL 3) and "Dependency floor (nowo-tech/transaction-* lowest, demo lock)", with `.scripts/check-demo-lock.py`.
- `nowo:anonymize:run` reports a lock conflict (deadlock, lock wait timeout, serialization failure) with its own message: the current chunk was rolled back, previous chunks (if any) are committed, and a re-run is safe.

### Changed

- Demo uses the UiKit base style and FormKit forms (REQ-DEMO-014/015).
- Each chunk runs in one transaction through `nowo-tech/transaction-doctrine` (`DoctrineTransactionRunner::forConnection()`, new requirement `^1.6`, with `nowo-tech/transaction-contract ^1.0`). After a failure the levels it opened are rolled back, savepoint-aware. A lock conflict is rethrown from `AnonymizeService::anonymizeEntity()` as `Nowo\TransactionContract\TransientStorageFailure` (a `RuntimeException`, with the DBAL exception as previous) instead of the DBAL exception.
- Outside a dry run, the chunk's rows are read again by key with a row lock (`FOR UPDATE OF` on PostgreSQL and MySQL 8+, `FOR UPDATE` on MariaDB and MySQL 5.7, none on SQLite) inside the chunk's transaction. An application write to one of those rows waits until the chunk commits.
- `doctrine/dbal` requirement raised to `^3.8.2 || ^4.0` (transaction-doctrine's floor).

### Fixed

- Tables with a composite primary key are read in keyset chunks instead of `LIMIT/OFFSET`. If the application deleted a row of a chunk already done during a run, the next row shifted out of the run and stayed un-anonymized. This affected every table in 1.0.12–1.3.0, and tables with a composite key in 1.4.0–1.6.2 (single-column keys moved to keyset chunks in 1.4.0).
- Key values in the chunk SQL follow the key column's mapped type: inline only for `integer`, `smallint` and `bigint` columns, quoted otherwise. Since 1.4.0, a digit-only value of a string primary key (for example `VARCHAR` `'189'`) was inlined as a number. On MySQL and MariaDB the column was then compared numerically: later rows were skipped and stayed un-anonymized while the run reported success, or rows were matched twice (`'9x' = 9`). On PostgreSQL the run failed on the second chunk. Affected: single-column string keys in 1.4.0–1.6.2.
- A full chunk whose last row has no key value fails the run with a message, instead of stopping silently and reporting success.
- The values written for a row are computed from its current, locked version. Before, an application write that landed between the chunk's read and its `UPDATE` (for example, an erased e-mail) could be overwritten with a masked or hashed form of the old value. A column the application had just filled in could also be skipped, because the run had read it as `NULL`.
- A table without a primary key now fails the run before anything is written. Before, it could stop after the first chunk and report the rest as done. Mapped ORM entities always have a key.

## [1.6.2] - 2026-11-12

Target: **1.6.2** (patch).

### Fixed

- **Console boundary counter could leak or underflow in long-lived console processes (REQ-RUNTIME-002, audits NM and
  NL L1, Low).** `AnonymizeConsoleBoundaryListener` counted commands with `++` on `console.command` (4096) and `--`
  on `console.terminate` (-4096). A `console.terminate` listener in between that threw or stopped propagation (or a
  throwing `console.error` listener, so Symfony skipped `console.terminate`) left the depth above zero for the rest of
  the process, so the outermost command never cleared the faker cache again; a `console.command` listener above 4096
  that threw or stopped propagation skipped the `++` while the `--` still ran, so a nested command cleared the outer
  run's fakers mid-run. The runs are now tracked by the new internal `Worker\UnitOfWorkFrames`, fed at `PHP_INT_MAX`
  (audits NL2-v and NL2-v2, same design as PageBuilderKitBundle): one frame per console run keyed by the Command AND
  its input (a command that runs itself in-process is two frames); a terminate removes its own frame and the nested
  frames above it, a terminate without a frame never removes another run's frame; `console.error` marks the frame as
  failing and a frame still failing (its error listener threw) is dropped at the next command. The outermost run now
  also clears the cache when it STARTS (right after its frame is pushed), so a run whose terminate never came cannot
  hand its fakers to the next one (audit NL L1); the end-of-run clear keeps its priority. New `reset()` for the
  bookkeeping only; the service is no longer autoconfigured (explicit `kernel.event_subscriber` tag), so it is not
  tagged `kernel.reset`.

### Tests

- `AnonymizeConsoleBoundaryListenerTest` through a real console `Application` and event dispatcher: outermost start and
  end clears, nested run, throwing terminate listener of a nested run, unknown nested command, nested `console.command`
  stopped above 4096, self-recursive command with a throwing error listener, error listener at `PHP_INT_MIN`, `reset()`;
  unit tests for `UnitOfWorkFrames`.

## [1.6.1] - 2026-11-12

Target **1.6.1** (patch). REQ-RUNTIME-002 (FrankenPHP worker mode with kernel reset false): the faker cache is cleared
at the end of every console command, and a seeded `shuffle` faker no longer reseeds PHP's global `mt_rand()`. Same
anonymized values. See [UPGRADING](UPGRADING.md#to-161).

### Fixed

- **`AnonymizeService` faker cache cleared at the outermost `console.terminate`.** It was cleared only by
  `kernel.reset`, so a process that keeps one kernel without the services resetter (FrankenPHP worker mode with kernel
  reset false, a scheduler or harness running commands in-process) kept the faker instances of one run for the next.
  New `EventListener\AnonymizeConsoleBoundaryListener` (`@internal`, registered by the bundle) counts the command
  nesting depth, so a command run from another command (`Application::doRun()`) never clears the outer run's fakers.
  `reset()` / `kernel.reset` still clear it too.
- **`ShuffleFaker` with a `seed` no longer touches the global `mt_rand()` state.** It called `mt_srand($seed)`, then
  `mt_srand()` to "restore" it, which reseeded the process-wide generator at random: a caller's own `mt_srand()`
  sequence (Faker's `seed()` uses it) was lost after every seeded shuffle. It now shuffles with a local `Random\Randomizer(new Random\Engine\Mt19937($seed))`,
  which returns exactly the value 1.6.0 returned for the same seed and pool. Without a `seed`, `shuffle()` on the
  global generator is used as before.

### Tests

- `ShuffleFakerSeedEquivalenceTest`: for 9 seeds (including 0, negative, above 2^32, `PHP_INT_MAX` and a numeric
  string) × 5 pools (lists, string keys, one or two values) with and without `exclude`, the new output equals the 1.6.0
  algorithm; six outputs recorded from 1.6.0 on PHP 8.2.35 are pinned; a seeded call leaves the caller's `mt_rand()`
  sequence intact.
- `AnonymizeConsoleBoundaryListenerTest`: the outermost terminate clears the cache, a nested command keeps it, the
  depth never goes below zero.
- `WorkerKeptAliveKernelTest`: one kernel, the services resetter never runs, `nowo:anonymize:run --force` 120 times
  over two entity sets in alternation (3 and 4 rows, one excluded row each). Every run anonymizes exactly its own rows
  and nothing of the other set, the seeded shuffle gives the same city on every run, the faker cache is empty after
  every command, and memory grows less than 2 MiB after a 20-run warm-up.

### Changed

- CI: new Igor job (`composer igor`, REQ-CS-008), as in the sibling bundles.
- Docs: `docs/FRANKENPHP-WORKER-AUDIT.md` re-audited for 1.6.1 (it still described v1.0.47 as "not applicable");
  README states kernel reset false support.

## [1.6.0] - 2026-11-12

Target **1.6.0** (minor). REQ-ARCH-001 rule 3: the anonymizer SPI and the five events can be used without Doctrine
types. Standard hosts: nothing to change; the anonymized rows and columns are exactly those of 1.5 (equivalence tests).

### Added

- **`Nowo\AnonymizeBundle\Service\RowAnonymizerInterface`**, the ORM-free twin of `EntityAnonymizerServiceInterface`:
  `supportsBatch()`, `anonymizeRow(AnonymizeTarget $target, array $record, bool $dryRun)` and
  `anonymizeRows(AnonymizeTarget $target, array $records, bool $dryRun)`. Selected as before
  (`#[Anonymize(anonymizeService: ...)]` / `anonymize_service:`) and collected by the plugin locator. A service that
  implements both interfaces is called through the new one.
- **`Nowo\AnonymizeBundle\Metadata\AnonymizeTarget`** value object: entity class, table, primary-key columns,
  field => column map and discriminator; names only, no connection parameters.
- Event accessors without Doctrine types: `getTableName()` and `getTarget()` on `BeforeEntityAnonymizeEvent`,
  `AfterEntityAnonymizeEvent` and `AnonymizePropertyEvent` (plus `getEntityClass()` and `getFieldName()` on the
  latter), `getEntityManagerName()` on `BeforeAnonymizeEvent` / `AfterAnonymizeEvent`, and a static `create()`
  factory on every event.
- Tests: column-by-column equivalence of the deprecated and the new paths on fixture data (real and dry runs, row by
  row and by batch, service and property-listener paths); DDD host kernel (XML mapping, own `ManagerRegistry`, no
  DoctrineBundle) with `lint:container` for a service on the new port only, the deprecated port only and both.
  Edge cases (audit MY-A-1): composite primary key (OFFSET paging), single-table inheritance child, `mark_anonymized`
  with a service, include / exclude patterns dropping rows inside batch chunks.

### Deprecated

- `EntityAnonymizerServiceInterface` (removed in 2.0): implement `RowAnonymizerInterface`. A service that implements
  only the old interface still works unchanged and triggers a deprecation once per class and run.
- On the events: the constructors that take Doctrine objects (use `create()`), `getEntityManager()`, `getMetadata()`,
  `getReflection()` (entity events) and `getProperty()` (`AnonymizePropertyEvent`). They keep returning the run's
  objects until 2.0.

### Security

- The events no longer hold the entity manager in a property: a VarDumper dump, `var_export()`, `print_r()` or an
  `(array)` cast of an event does not show the connection parameters (password included). The deprecated getters read
  it from an internal `WeakMap`.

### Unchanged (data-destructive tool)

- Dry run, environment guards, `--force` confirmation, per-chunk transactions and their nesting-level checks, batch
  sizes and keyset pagination, include / exclude patterns and the `anonymized` flag rules are unchanged.

## [1.5.0] - 2026-11-11

Entity and field selection from configuration (DDD hosts without attributes); pattern and anonymized columns resolved case-insensitively on PostgreSQL; a missing mapped column fails instead of keeping the value. See [UPGRADING](https://github.com/nowo-tech/AnonymizeBundle/blob/v1.5.0/docs/UPGRADING.md#to-150).

### Added

- **Selection without attributes**: `nowo_anonymize.entities.<FQCN>` (entity settings of `#[Anonymize]`) with
  `properties.<field>` (settings of `#[AnonymizeProperty]`), so a plain-PHP domain mapped in XML can be anonymized.
  Attributes win (class-level `#[Anonymize]`; `#[AnonymizeProperty]` on the same field). Unknown classes fail the
  container build; a configured field that matches no property is reported by the pre-flight checks.
- `Nowo\AnonymizeBundle\Metadata\AnonymizeMetadataProviderInterface` (port) and `ConfigAnonymizeMetadataProvider`
  (default, reads the configuration); alias the interface to read the selection from elsewhere.
- `mark_anonymized: true` sets the `anonymized` column (when the table has it) for configured classes without
  `AnonymizableTrait`; `nowo:anonymize:generate-column-migration` covers them. `AnonymizeService::marksAnonymized()`.
- Embedded value objects mapped in XML are discovered from the Doctrine metadata
  (`AnonymizePropertyDiscovery::discover($reflection, $metadata, $configured)`,
  `AnonymizeService::getAnonymizableProperties($reflection, $metadata)`; both new parameters are optional).
- Tests: XML-mapped host (no attributes, XML embeddable, `anonymized` column without the trait) run end to end.

### Fixed

- **A typo in a pattern key no longer skips personal data silently (audit LQ-N-L1).** The pre-flight checks now
  require every include / exclude pattern key, entity- or property-level, from attributes or configuration, to be a
  column of the entity's table (including to-one join columns and the discriminator) or `association.field` of an
  owning to-one relation with a single join column. Before, an unknown key matched no row: an include pattern with a
  typo left every row untouched and the run exited 0. Plain keys are matched without letter case, on both sides
  (audit LQ-N-D-L1): PostgreSQL folds an unquoted camelCase column such as `accountStatus` to `accountstatus` (Oracle
  to upper case), so the run now finds the row key that differs only in case, and pre-flight accepts either
  spelling. A key that fits two columns differing only in case is refused. For a JOINED inheritance child only the
  columns of its own table are accepted (audit LQ-N-D-I1): the run reads that table alone, so inherited columns and
  the root discriminator were never in the row. A PostgreSQL CI job covers these cases.
- **Anonymised camelCase columns work on PostgreSQL / Oracle (audit LQ-N-D2-L1).** With Doctrine's default naming
  strategy (or an explicit `name: 'fullName'`), PostgreSQL stores an unquoted `fullName` as `fullname`. Pre-flight
  refused such a property ("case mismatch"), and a direct `AnonymizeService::anonymizeEntity()` call skipped it while
  still counting the row as updated, so the value was kept. Now pre-flight accepts the one column that differs only in
  letter case (two such columns are refused as ambiguous), and the run reads and writes the row's own key, for
  anonymised and identifier columns. A mapped anonymised column that is missing from the rows throws a
  `RuntimeException` (the chunk is rolled back) instead of being skipped silently.
- **A mis-cased class key in `nowo_anonymize.entities` fails the container build (audit LQ-N-L2)** instead of being
  accepted by the case-insensitive `class_exists()` and then selecting nothing.

### Documentation

- USAGE "Using it from a DDD / hexagonal application" shows both paths; CONFIGURATION documents `entities`.

## [1.4.1] - 2026-11-10

`BeforeEntityAnonymizeEvent` is dispatched (it never was before 1.4.1), and a run fails instead of reporting updates when host code leaves a transaction open. See [UPGRADING](https://github.com/nowo-tech/AnonymizeBundle/blob/v1.4.1/docs/UPGRADING.md#to-141).

### Fixed

- **`BeforeEntityAnonymizeEvent` is dispatched.** The event was documented (CONFIGURATION, USAGE) but never
  dispatched. `AnonymizeService::anonymizeEntity()` now dispatches it once per entity class, after counting the rows
  and before reading the first one, with the entity manager, metadata, reflection, row count and dry-run flag. It is
  informational (no skip flag); what is anonymized does not change. Listeners on `BeforeEntityAnonymizeEvent` never
  ran in any release before 1.4.1 (0.0.13 – 1.4.0).
- **A transaction left open by host code no longer reports success.** `anonymizeEntity()` records the connection's
  transaction nesting level before dispatching `BeforeEntityAnonymizeEvent` and checks it after the listeners and
  after the last chunk. If a listener or an entity anonymizer service changed it, the run throws a `RuntimeException`
  instead of reporting "updated N" for writes that sit in an uncommitted outer transaction.

### Documentation

- The `anonymized` flag is written only for classes that use `AnonymizableTrait` (and only on rows the bundle
  updated); documented, with writing it whenever the column exists planned for 1.5. New "Using it from a DDD /
  hexagonal application" section in USAGE.

### Tests

- Unit and integration tests build real `Doctrine\DBAL\Schema\Column` objects instead of mocks. With
  doctrine/dbal 4.5.1, a mocked `Column::getObjectName()` cannot be generated (`UnqualifiedName` is final), which
  broke the suite on every CI job. Runtime code is unaffected.

## [1.4.0] - 2026-10-28

Performance: anonymization reads single-key tables with keyset chunks instead of LIMIT/OFFSET. See [UPGRADING](UPGRADING.md#to-140).

### Performance

- **Keyset chunks.** Rows were read with `LIMIT n OFFSET k`, so every chunk re-scanned all previous rows (O(n²) on
  large tables). Entities with a single-column primary key are now read with `WHERE pk > :last ORDER BY pk LIMIT n`;
  composite keys keep `LIMIT/OFFSET`.

## [1.3.0] - 2026-10-27

Closed service locator, 100% coverage, demo MySQL/Postgres only; SEC-004: --stats-only guard bypass fixed, HMAC hash_preserve key, owner-only exports/history/stats, argv subprocesses, mongosh name escaping See [UPGRADING](UPGRADING.md#to-130).

### Security

Fixes from the independent SEC-004 audit of 2026-10-27 (see [SECURITY.md](SECURITY.md)).

- **M1 — `--stats-only` bypassed the destructive-run guards (affects 1.0.33 / 1.1.0 → 1.2.4).** `--stats-only` only reduces the output but did not imply `--dry-run`, and it skipped both the non-interactive `--force` requirement and the TRUNCATE confirmation: `nowo:anonymize:run --stats-only -n` overwrote every `#[Anonymize]` table and emptied `truncate: true` tables without `--force` or a prompt. It now needs `--force` (or `--interactive` on a terminal) like any other writing run and the TRUNCATE prompt is always asked unless `--force`.
- **TTY confirmation (I9):** a run attached to a terminal without `--force` / `--interactive` / `--dry-run` lists the target databases (driver, host, database — never credentials) and asks `Anonymize these databases now?` (default: no).
- **L1 — `hash_preserve` is a keyed HMAC.** `HashPreserveFaker` used `sha256(value . salt)` with `%kernel.secret%` as default salt (md5/sha1 allowed; the `copy` / `pattern_based` fallbacks hashed **unsalted**). It is now `hash_hmac('sha256' | 'sha512', ...)` with a dedicated key: new `nowo_anonymize.hash_preserve.key`, default `%env(default::NOWO_ANONYMIZE_HASH_KEY)%`, at least 32 characters, placeholders rejected; without a usable key the faker fails. md5/sha1 are rejected, the per-attribute `salt` becomes non-secret context, fallbacks reuse the same key, `hash_preserve.default_salt` is deprecated (alias of `key`), `kernel.secret` is no longer used. Outputs change — see [UPGRADING.md](UPGRADING.md#unreleased).
- **L2 — owner-only files.** Export directory `0700`, dumps / archives `0600` (pre-created before the dump tool writes, so they are never world-readable); history directory `0700`, run files and `index.json` `0600`; statistics directory `0700`, `--stats-json` / `--stats-csv` files `0600`.
- **L3 — no partial dumps.** A failed / timed-out `pg_dump` (like `mysqldump`) deletes its output; the `mongodump` BSON directory is always removed (also on failure); `gzip` / `bzip2` / `tar` exit codes are checked and partial archives removed (the plain dump is kept). Previously a missing `gzip` / `bzip2` also deleted the plain dump.
- **L4 — Flex recipe.** The recipe no longer appends `APP_ENV=dev` to the host `.env` (new recipe `1.3`; removed from `0.0.1` too). The 1.3 post-install message documents `NOWO_ANONYMIZE_HASH_KEY`.
- **L5 — MongoDB script generation.** `nowo:anonymize:generate-mongo-field` rejects database / collection names outside `[A-Za-z0-9_.-]` (and `system.*`) and emits them as JSON literals (`db.getSiblingDB(...)`, `db.getCollection(...)`, indexed result variables) instead of raw JavaScript.
- **I1:** duck-typed custom fakers (`generate()` / `__invoke()` without `FakerInterface`) trigger a deprecation; they will not be resolved in 2.0.
- **I2:** export tools run as an argument vector without a shell (new `ArgvCommandRunnerInterface`, implemented by `SystemCommandRunner`; `PGPASSFILE` is passed as environment). Custom runners implementing only `CommandRunnerInterface` still receive an escaped command string.
- **I3:** history `index.json` entries are only read or deleted (`--cleanup`) when they point at a `run_*.json` file directly inside the history directory.
- **I4:** `--stats-json` / `--stats-csv` paths are also rejected when they leave `stats_output_dir` through a symlinked directory or point at a symlink.
- **I6:** `nowo:anonymize:info` reads only the columns used by patterns (no `SELECT *`; no rows without patterns) and masks option values named like `salt`, `key`, `secret`, `password`, `token`.
- **I7:** `nowo:anonymize:export-db` prints only the exception class of a failed export; the message (which may echo connection details) is shown with `-vv`.
- **I8:** export clean-up removes symlinks without following them; a MongoDB database name must be a plain name (no path).
- **N1 — directories from older versions.** Export, history and statistics directories created `0755` by ≤ 1.2 are tightened to `0700` when the process owns them (new `@internal` `PrivateDirectory`); ZIP archives (dump and MongoDB) are built in a fresh `0700` staging directory, made `0600` and only then moved into place, so they are never exposed with umask permissions. Dump files replace a planted symlink instead of following it.
- **N2 — `--interactive` is not consent.** `--interactive` without a terminal (e.g. `-n`, cron) no longer counts as an opt-in: such runs need `--force` or `--dry-run`. `--interactive --stats-only` on a terminal now confirms the target databases (the interactive summary, which is skipped with `--stats-only`, used to be the only prompt); the interactive summary lists the targets too.
- **Key quality (I-a).** Besides placeholders, keys with fewer than 8 distinct characters are rejected, and committed demo / test keys (`not-a-secret`, `demo-only`, `test-only`) are accepted only when `kernel.environment` is `test`. The demo no longer ships a key: `make up` writes a random one into the local `.env`.
- **Pre-flight key check (I-b).** When an entity uses `hash_preserve` (also as `fallback_faker`), a missing or unusable key fails the pre-flight checks before any row is written (no half-anonymized tables).
- **MongoDB dump directory (I-c).** If `<output_dir>/<database>` already exists as a symlink, the export is refused and nothing is deleted.
- `symfony/deprecation-contracts` is now a direct requirement.

### Changed

- **Custom service resolution (REQ-DI-001):** `FakerFactory` and `AnonymizeService` no longer receive the whole service container (`@service_container`). A new compiler pass (`AnonymizeServiceLocatorPass`) builds a closed service locator with every service implementing `FakerInterface` or `EntityAnonymizerServiceInterface`, services tagged `nowo_anonymize.faker` / `nowo_anonymize.entity_anonymizer`, public services exposing `generate()` / `__invoke()` (the documented duck-typed contract) and their aliases. Custom fakers and `anonymizeService` anonymizers **no longer need `public: true`**; a private duck-typed service must be tagged `nowo_anonymize.faker`. Constructor signatures are unchanged. See [UPGRADING.md](UPGRADING.md#unreleased).
- **`--locale` keeps custom services:** `nowo:anonymize:run --locale xx_XX` (a locale different from `nowo_anonymize.locale`) now keeps resolving `type: 'service'` fakers, `anonymizeService` anonymizers and locale-independent built-ins (e.g. `hash_preserve` with its configured salt); previously it rebuilt the service without the container. New `FakerFactory::withLocale()` / `AnonymizeService::withLocale()`.
- **Entity anonymizer lookup:** the `anonymizeService` is resolved once per entity (on the first non-empty chunk) instead of once per record.
- **Relationship patterns:** patterns on `association.field` join only owning to-one associations; collection or inverse-side associations are ignored (they used to throw a Doctrine mapping error). Several pattern fields on the same association now share one JOIN and are all selected (only the first one was selected before). The discriminator filter of polymorphic entities is qualified with the main table alias.
- **Polymorphic entities on ORM 2:** the discriminator filter (STI/CTI anonymize and truncate) now also reads the legacy array discriminator mapping instead of silently ignoring it.
- **Type conversion:** generated values are cast according to the **column** type also when the column name differs from the property name (e.g. `#[ORM\Column(name: 'customer_age', type: 'integer')]`).
- **Stats output directory:** an unusable `stats_output_dir` (e.g. below a file) reports a single "Unable to create or resolve stats output directory" error instead of a PHP warning.
- **Demo (REQ-DEMO-011):** the Symfony 8 demo no longer uses a SQLite file database: the `sqlite` DBAL connection / entity manager, `DATABASE_URL_SQLITE`, the `pdo_sqlite` extension in the demo image and the tracked `demo/docker/init/sqlite/init.sqlite` dump were removed; MySQL (default) and PostgreSQL run as Compose services. The bundle itself still supports SQLite.
- **Tests (REQ-TEST-003, REQ-SF-005):** `phpunit.xml.dist` no longer excludes `AnonymizeCommand`, `AnonymizeService` and `OrmHelper`; `src/` is at **100%** lines and `make test-coverage` (`.scripts/php-coverage-percent.sh`, `PHP_COVERAGE_MIN`, default 100) and the CI `coverage` job fail below 100%. PHPUnit's native deprecation gate is enabled (`failOnDeprecation`, `ignoreSuppressionOfDeprecations`, `restrictDeprecations="false"`) because `SYMFONY_DEPRECATIONS_HELPER` has no effect without `symfony/phpunit-bridge`. New end-to-end tests run `nowo:anonymize:run` against a real Doctrine ORM + SQLite (in memory) schema.

### Fixed

- **Demo:** the MySQL init dump (`demo/docker/init/mysql/init.sql`) started with mysqldump's password warning, so MySQL aborted its first start on a fresh volume (ERROR 1064); the line was removed.
- **History file name:** `AnonymizationHistoryService::saveRun()` names the file from the injected clock (the entry timestamp) instead of the system time, so the path stored in the history index always matches (REQ-DI-001 clock rule).
- **`pattern_based` fallback locale:** the fallback faker used a **random** locale (it read Faker's deprecated `Generator::$locale` magic property, which triggered a deprecation and returned a random `locale()` value); it now uses the configured locale.

### Removed

- `Nowo\AnonymizeBundle\Internal\KernelParameterBagAdapter` (`@internal`, unused by the bundle).

### Documentation

- `preserve_null`: documented the actual behaviour — `NULL` originals are never anonymized, so the option has no additional effect (the unreachable code path was removed).

- Demo: every delete button (list and show pages, Doctrine and MongoDB) renders through a Symfony Form Type (`App\Form\CsrfOnlyType` built by `App\Form\DeleteFormFactory`, exposed to Twig as `demo_delete_form()`: form `delete_{id}`, CSRF token id `delete{id}`, same routes, classes and confirm prompts), and the MongoDB `new` / `edit` pages (analytics event, customer profile, device info, transaction log, user activity) use Form Types (`App\Form\Mongo\*DocumentType`) instead of hand-rolled inputs; delete, create and update actions validate with `handleRequest` + `isValid()` (REQ-TWIG-005).
- **Developer tooling (REQ-MAKE-002):** `make release-check` runs the full REQ-MAKE-002 chain in order (ensure-up, co-author and open-PR gates, composer-sync, cs-fix, cs-check, rector-dry, phpstan, igor, test-coverage, demo release-check). New `make check-no-raw-html-form` target (`.scripts/check-no-raw-html-form.sh`, REQ-TWIG-005); fails on raw `<form>` / `<input>` / `<textarea>` / `<select>` in demo templates and runs in the chain after `check-open-prs`. `check-twig-extra` does not apply (no bundle Twig views).
- **Demo (REQ-TWIG-003):** the `new` / `edit` pages of every demo entity render the form through the child loop instead of one `form_row(form.x)` (or `form_widget(form)`) per page: field-list pages share `templates/_form_fields.html.twig` (one Bootstrap grid, column class per field from a name-keyed map), the others loop directly. Field order, `attr` classes (`form-control` / `form-select`, textarea rows) and the cache-value hint moved into the demo FormTypes.

## [1.2.4] - 2026-10-21

Dependency refresh, logged destructive commands, PHPDoc on public API, measured coverage in README. See [UPGRADING](UPGRADING.md#to-124).

### Changed

- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19).
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).
- `nowo:anonymize:run` and `nowo:anonymize:export-db` log start / finish / failure through the PSR-3 logger (optional constructor argument, autowired): command, action, connections and dry-run only, never DSNs or row data (REQ-OBS-001); documented in `docs/SECURITY.md` (Logging), whose release checklist gains the AI security audit item (REQ-SEC-002).
- PHPDoc on every public method (REQ-CS-001); Rector's `ClosureToArrowFunctionRector` applied; README publishes the measured coverage (REQ-TEST-007); the co-author check accepts git worktrees.
- Documentation: wave-1 REQ compliance — README documentation list order, CONTRIBUTING Cursor Agent queue settings, TOCs for long docs, Engram ↔ spec-driven cross-reference, demo READMEs link DEMO-FRANKENPHP, Spec Kit inventory refresh (83/83).

## [1.2.3] - 2026-10-13

### Security

- **Demo (Symfony 8)**: `mongodb/mongodb` raised to `^2.5` (2.5.0; fixes CVE-2026-81525 and CVE-2026-88023, both affecting `<2.4.2`) and `ext-mongodb ^2.5` declared; the demo image pins `pecl install mongodb-2.5.4`. Rebuild the demo image (`make -C demo build-symfony8`). Bundle root: `composer audit` clean (the bundle does not depend on `mongodb/mongodb`).

### Fixed

- **Demo (Symfony 8)**: `doctrine_fixtures` configuration moved under `when@dev` / `when@test`, so `APP_ENV=prod` no longer fails on the dev-only DoctrineFixturesBundle config.

## [1.2.2] - 2026-10-13

### Fixed

- **FakerFactory autowiring**: `Nowo\AnonymizeBundle\Faker\FakerFactory` and `FakerFactoryInterface` are now aliased to `nowo_anonymize.faker_factory`, so app services (custom anonymizers, helpers) can autowire the factory by type instead of injecting `@nowo_anonymize.faker_factory` explicitly. The docs already claimed the class was a service id; it was not.

## [1.2.1] - 2026-10-13

### Fixed

- `nowo:anonymize:export-db` (MySQL): quotes in the database password are now escaped in the temporary `--defaults-extra-file`; a password containing `"` followed by `#` was truncated by MySQL's option-file parser.

## [1.2.0] - 2026-10-13

### Security

- `nowo:anonymize:export-db`: database passwords are no longer visible in the process list. `mysqldump` gets them from a temporary `0600` `--defaults-extra-file` (was `--password=`), `pg_dump` from a `0600` `PGPASSFILE` (was an inline `PGPASSWORD=` in the shell command) and `mongodump` from a `0600` `--config` file; the files are removed after the run.
- `mysqldump` now writes with `--result-file` instead of `> file 2>&1`: warnings/errors can no longer be written into the dump, and a failed dump is deleted.

### Fixed

- `export.enabled` is now enforced: `nowo:anonymize:export-db` refuses to run (exit code 1) when export is not enabled.
- `export.connections` is now used when `--connection` is not given (empty list = all connections).
- MongoDB export honours the full `MONGODB_URL` (credentials, replica set, options) instead of only host and port. Requires mongodump ≥ 100.3.0 (`--config`).
- `AnonymizeService` introspects the `anonymized` column (AnonymizableTrait) once per table instead of once per updated row.

### Changed

- Minimum Symfony version raised to **6.4** (`^6.4 || ^7.0 || ^8.0`): the bundle uses `#[AsAlias]` (Symfony 6.3+) and CI only tests 6.4+.

## [1.1.2] - 2026-10-13

### Changed

- Development: `composer.json` pins `config.platform.php` to 8.2.0 so the committed lock stays installable on the minimum PHP; CI overrides the platform per matrix cell.
- CI: GitHub Actions aligned with the org baseline (`actions/checkout` v7, `codecov/codecov-action` v7, `actions/cache` v6).

### Dependencies

- `doctrine/orm` 3.7.4 → 3.7.5 (development lock; #28).

## [1.1.1] - 2026-10-09

### Fixed

- **PHPStan 2.3.1:** removed a redundant null-coalesce on the always-present `fieldName` offset in `AnonymizeCommand` (debug listing) and an always-true `assertInstanceOf` in `AnonymizeStatisticsTest`.

### Dependencies

- `igor-php/igor-php` require-dev constraint bumped to `^0.10.0` (Dependabot).
- Bundle lock (dev tooling): `phpstan/phpstan` 2.3.1, `phpstan/phpstan-phpunit` 2.1.1, `rector/rector` 2.7.0, `nowo-tech/phpstan-frankenphp` 1.2.3, `doctrine/orm` 3.7.4, Symfony 7.4.20.
- Demo `symfony8`: Symfony 8.1.8, `doctrine/orm` 3.7.4, `doctrine/dbal` 4.5.0, `twig/twig` 3.30.0; regenerated `config/reference.php`.

## [1.1.0] - 2026-09-28

### Security

- Non-interactive anonymization without `--dry-run` now requires `--force` (or `--interactive`). Prevents accidental destructive CLI runs.

## [1.0.49] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

### Changed

- **Worker safety (Igor):** justified `// @igor-ignore` annotations and/or `ResetInterface` / request-scoped fixes so `make igor` passes on package `src/`.

### Fixed

_(none)_

### Removed

_(none)_

### Documentation

_(none)_

---

[1.7.2]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.7.2
[1.7.1]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.7.1
[1.7.0]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.7.0
[1.6.2]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.6.2
[1.6.1]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.6.1
[1.6.0]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.6.0
[1.5.0]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.5.0
[1.4.1]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.4.1
[1.4.0]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.4.0
[1.3.0]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.3.0
[1.2.4]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.2.4
[1.2.3]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.2.3
[1.2.2]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.2.2
[1.2.1]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.2.1
[1.2.0]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.2.0
[1.1.2]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.1.2
[1.1.1]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.1.1
[1.1.0]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.1.0
[1.0.49]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.0.49

## [1.0.48] - 2026-09-25

### Added

- **Doctrine embeds**: `#[AnonymizeProperty]` on `#[ORM\Embeddable]` fields is discovered via host `#[ORM\Embedded]` properties (Doctrine paths like `phoneNumber.number`). Implemented in `AnonymizePropertyDiscovery`; used by `AnonymizeService`, pre-flight checks, `nowo:anonymize:run`, and `nowo:anonymize:info`.

### Changed

- Property discovery results now include `fieldName` (Doctrine field path). Callers that only used `property->getName()` for column resolution should prefer `fieldName` (commands updated).

### Fixed

_(none)_

### Removed

_(none)_

### Documentation

- **USAGE.md**: section “Doctrine embeds (`#[ORM\Embedded]`)”.
- **UPGRADING.md** / **README.md**: status **1.0.48**.

---
## [1.0.47] - 2026-09-24

### Added

_(none)_

### Changed

_(none)_

### Fixed

- **FrankenPHP worker (W-01)**: `AddressFaker`, `CountryFaker`, and `LanguageFaker` use a local generator for `country` / `locale` overrides instead of reassigning the shared `$this->faker`.
- **FrankenPHP worker (W-02)**: `HashFaker` no longer uses Faker `unique()` (unbounded memory on shared services).
- **FrankenPHP worker (W-03)**: `AnonymizeStatistics` implements `ResetInterface` for `kernel.reset` / `services_resetter`.

### Removed

_(none)_

### Documentation

- **FRANKENPHP-WORKER-AUDIT.md**: worker audit; W-01–W-03 closed (residuals Low: W-04 / W-05).
- **UPGRADING.md** / **README.md**: status **1.0.47**; README link to the worker audit.

---
## [1.0.46] - 2026-08-24

### Changed

- **Demos:** MySQL env policy in FrankenPHP stack (REQ-DEMO-011).
- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).
- **Style:** PHP CS Fixer alignment.

### Notes

- **No API or configuration changes** for integrators unless noted above.

### Changed

- **Demos:** MySQL env policy in FrankenPHP stack (REQ-DEMO-011).
- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).
- **Style:** PHP CS Fixer alignment.

### Notes

- **No API or configuration changes** for integrators unless noted above.
[1.0.48]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.0.48
[1.0.47]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.0.47
[1.0.46]: https://github.com/nowo-tech/AnonymizeBundle/releases/tag/v1.0.46

## [1.0.45] - 2026-08-19

### Security

- **CI:** run `composer audit --locked` after dependency install (REQ-SEC / P3).

## [1.0.44] - 2026-08-18

### Changed

- **Demos:** pin `nowo-tech/hot-reload-bundle` to `^1.4` with FrankenPHP Mercure/`hot_reload` (`dev`/`test` only).

## [1.0.43] - 2026-08-18

### Added

- **Demo Symfony 8**: `nowo-tech/hot-reload-bundle` (dev) with Caddyfile Mercure / `worker { watch }` and `config/packages/dev/nowo_hot_reload.yaml`; `twig/extra-bundle` + `twig/string-extra`.

### Changed

- **Dependencies (dev)**: `rector/rector` 2.6.1 → **2.6.2** (#15); `nowo-tech/phpstan-frankenphp` 1.0.3 → **1.1.0** (#14).
- **Demo**: lock refresh (`doctrine/orm` 3.6.8, Symfony cache 8.1.4, etc.).

### Fixed

_(none)_

### Removed

_(none)_

### Documentation

- **README.md** / **ROADMAP.md**: shipped features vs archived 0.x phases (#16); status **1.0.43**.
- **DEMO-FRANKENPHP.md**: Twig Inspector + Hot Reload required together on FrankenPHP demos (dev/test only).
- **UPGRADING.md**: section for 1.0.43.

---
## [1.0.42] - 2026-08-10

### Added

- **`hash_preserve.default_salt`**: when unset (`null`), `HashPreserveFaker` uses `%kernel.secret%` if the per-call `salt` option is empty (#13).

### Changed

- **Security (REQ-SEC-004)**: `EnvironmentProtectionService` also inspects Doctrine connection `url` / `host` / `dbname` (not only `DATABASE_URL` / `MONGODB_URL`) (#13).
- **CI**: `actions/stale` 10 → 11; `sync-releases.yml` avoids passing full release bodies through `GITHUB_OUTPUT` / env (fixes ARG_MAX / “Argument list too long”).

### Fixed

- **Stats export paths**: `--stats-json` / `--stats-csv` must stay under `stats_output_dir`; paths that escape the base (including absolute paths outside it) are rejected (#13).
- **`hash_preserve`**: empty salt no longer produces unsalted hashes by default (#13).

### Removed

_(none)_

### Documentation

- **SECURITY.md** / **CONFIGURATION.md**: DSN Doctrine checks, stats path guard, `hash_preserve.default_salt`.
- **UPGRADING.md** / **README.md**: status **1.0.42**.

---
## [1.0.41] - 2026-08-01

### Added

_(none)_

### Changed

- **Demo Symfony 8**: refresh `composer.lock` (Symfony components → **8.1.2**) and regenerate `config/reference.php`.
- **Dependencies** (already on main via CI): root `composer.lock` bumps `friendsofphp/php-cs-fixer` **3.95.18**, `rector/rector` **2.5.9**.

### Fixed

_(none)_

### Removed

_(none)_

### Documentation

- **UPGRADING.md** / **README.md**: status **1.0.41**.

---
## [1.0.40] - 2026-08-01

### Added

_(none)_

### Changed

- **Dependencies**: refresh root `composer.lock` (dev Symfony components → 7.4.15 and related minors).
- **Demo Symfony 8**: `composer.lock` path reference updated to the current bundle HEAD.

### Fixed

_(none)_

### Removed

_(none)_

### Documentation

- **README.md**: TOC entry for [Tests and coverage](../README.md#tests-and-coverage); roadmap status **1.0.40**.
- **UPGRADING.md**: section for 1.0.40.

---
## [1.0.39] - 2026-07-29

### Added

_(none)_

### Changed

_(none)_

### Fixed

- **Demo Symfony 8**: `CustomReferenceFaker::generate()` accepts `FakerOptions|array` (aligned with `FakerInterface` since 1.0.35) so cache warm / `bin/console` no longer fatals after `make update-deps`.
- **Demo**: regenerate `config/reference.php` to include `environment_protection` (REQ-SEC-004).

### Removed

_(none)_

### Documentation

- **UPGRADING.md** / **README.md**: status **1.0.39**.

---
## [1.0.38] - 2026-07-29

### Added

_(none)_

### Changed

- **Makefiles (REQ-MAKE-010)**: root and `demo/` prefer Compose V2 (`docker compose`) via `$(COMPOSE)` / `COMPOSE_BIN`, with fallback to `docker-compose` V1 (same pattern as `demo/symfony8`).

### Fixed

_(none)_

### Removed

_(none)_

### Documentation

- **UPGRADING.md** / **README.md**: status **1.0.38**.

---
## [1.0.37] - 2026-07-29

### Added

_(none)_

### Changed

_(none)_

### Fixed

- **`demo-smoke` / CI (REQ-TEST-011)**: `demo/symfony8` Makefile uses `$(COMPOSE)` with Compose V2 (`docker compose`) fallback so GitHub Actions no longer fails with `docker-compose: No such file or directory`.
- **`make demo-smoke`**: retry HTTP 200 for up to ~60s after boot (FrankenPHP readiness).

### Removed

_(none)_

### Documentation

- **UPGRADING.md** / **README.md**: status **1.0.37**.

---
## [1.0.36] - 2026-07-29

### Added

_(none)_

### Changed

- **Makefiles (REQ-MAKE-009)**: root, `demo/`, and `demo/symfony8/` use `-include` for optional monorepo `../.scripts/Makefile*.mk` helpers so standalone GitHub Actions checkouts do not fail when those files are absent.

### Fixed

_(none)_

### Removed

_(none)_

### Documentation

- **UPGRADING.md** / **README.md**: status **1.0.36**.

---
## [1.0.35] - 2026-07-28

### Added

- **`FakerOptions`** DTO (`src/Faker/FakerOptions.php`) for typed faker options (REQ-PHP-001); `FakerInterface::generate()` accepts `FakerOptions|array` (array kept for BC at call sites).
- **`make demo-smoke`** + `.github/workflows/demo-smoke.yml`: boot `demo/symfony8` and assert HTTP 200 (REQ-TEST-011).
- **`psr/clock`**: `AnonymizationHistoryService` uses `ClockInterface` instead of bare `time()` (REQ-DI-001).

### Changed

- Console commands no longer inject `ContainerInterface`; explicit constructor dependencies + `services.yaml` wiring (REQ-DI-001).
- PHPStan: `ignoreErrors: []`, analyse clean at level 8 (REQ-CS-006).
- `AnonymizeBundle` is `final` (REQ-PHP-001).
- **`check-open-prs`**: resolve `owner/repo` from `origin` and pass `--repo` so `gh` works when remotes are not auto-detected (REQ-REL-003).

### Fixed

_(none)_

### Removed

_(none)_

### Documentation

- Table of contents on long docs (CHANGELOG, SECURITY, GITHUB_CI, SPEC-DRIVEN-DEVELOPMENT, DEMO-FRANKENPHP) (REQ-DOCS-005).
- **UPGRADING.md** / **README.md**: 1.0.35 notes (`FakerOptions`, DI); roadmap status **1.0.35**.

---
## [1.0.34] - 2026-07-27

### Added

- **`make check-open-prs`** / `.scripts/check-open-prs.sh`: fails when the GitHub repo has unresolved open pull requests; allows temporary `hold` / `do-not-merge` PRs with a future `review-by: YYYY-MM-DD` in the body (REQ-REL-003).

### Changed

- **`release-check`** (REQ-MAKE-002): order is now `ensure-up` → `check-no-cursor-coauthor` → `check-open-prs` → `composer-sync` → QA → demos.

### Fixed

_(none)_

### Removed

_(none)_

### Documentation

- **RELEASE.md** / **UPGRADING.md** / **README.md**: document the open-PR gate and bump status to **1.0.34**.

---
## [1.0.33] - 2026-07-27

### Added

- **`environment_protection.blocked_dsn_substrings`**: configurable DSN/host denylist so CLI refuses production-like `DATABASE_URL` / `MONGODB_URL` even with `--env=dev` (REQ-SEC-004).
- **`EnvironmentProtectedCommandTrait`**: shared env/DSN guard used by all `nowo:anonymize:*` commands.
- **`nowo:anonymize:run --force`**: required for non-interactive TRUNCATE confirmation.

### Changed

- **Security**: every anonymize CLI command runs `EnvironmentProtectionService` (kernel env, prod config/bundles registration, DSN denylist).
- **TRUNCATE**: requires interactive confirmation or `--force`; non-interactive runs without `--force` abort truncate.
- **DI / Symfony wiring (REQ-SF-003 / REQ-DI-001)**: commands inject `EnvironmentProtectionService` and `ManagerRegistry` where needed; redundant `console.command` YAML tags removed (`#[AsCommand]` only).
- **Export CLI**: `--compression` option default is now `null` (falls back to config or `gzip`).
- **CI / PHPUnit (REQ-SF-005)**: `SYMFONY_DEPRECATIONS_HELPER=max[direct]=0` in `phpunit.xml.dist` and GitHub Actions.

### Fixed

- **Coverage**: PHPUnit Lines coverage on measured `src/` restored to **100%** (with existing justified exclusions for large orchestration classes).

### Removed

_(none)_

### Documentation

- **SECURITY.md** / **CONFIGURATION.md**: document denylist, uniform command guards, and truncate/`--force` behaviour.
- **UPGRADING.md**: migration notes for 1.0.33 (constructor injection, `--force`).
- **README.md**: coverage badge/section **100%**; roadmap status **1.0.33**.
- **GitHub About**: Packagist website + discoverability topics (REQ-DOCS-018).

---
## [1.0.32] - 2026-07-23

### Added

_(none)_

### Changed

_(none)_

### Fixed

- **Tests / CI**: restore `assertInstanceOf` (and placeholder asserts) removed when enabling `treatPhpDocTypesAsCertain`, which made 72 tests risky under `failOnRisky=true` and failed PHPUnit with exit code 1.

### Removed

_(none)_

### Documentation

- **README.md**: roadmap status bumped to **1.0.32**.

---
## [1.0.31] - 2026-07-23

### Added

_(none)_

### Changed

- **PHPStan**: enable `treatPhpDocTypesAsCertain: true`; clear `phpstan-baseline.neon`; ignore `*.alreadyNarrowedType` only under `tests/` so production PHPDocs stay trusted.
- **`NullFaker`**: native return type narrowed from `mixed` to `null` (still returns `null` at runtime; compatible with `FakerInterface`).
- **Typing / PHPDoc**: align PHPStan level-8 annotations across services, commands, events, helpers, and attributes (no intentional public API change).
- **Tests**: polymorphic STI fixtures use `ClassMetadata::INHERITANCE_TYPE_SINGLE_TABLE` (value `1` is `NONE` in Doctrine, not STI).

### Fixed

- **STI / CTI truncate**: detect “no inheritance” via `ClassMetadata::INHERITANCE_TYPE_NONE` instead of comparing to `0` (Doctrine uses `1` for NONE).

### Removed

_(none)_

### Documentation

- **README.md**: FrankenPHP banner uses transparent PNG (`docs/images/frankenphp-friendly.png`); roadmap status bumped to **1.0.31**.

---
## [1.0.30] - 2026-07-23

### Added

_(none)_

### Changed

_(none)_

### Fixed

- **PHPStan**: suppress `frankenphp.classic.noUnlimitedIoTimeout` on the intentional `proc_open` test hook in `SystemCommandRunnerTest`.

### Removed

_(none)_

### Documentation

- **README.md**: FrankenPHP worker mode friendly callout with badge image (`docs/images/frankenphp-friendly.jpg`).
- **README.md**: coverage badge and roadmap status aligned with **≥99%** line coverage / current release.

---
## [1.0.29] - 2026-07-22

### Added

- **Dev**: `nowo-tech/phpstan-frankenphp` (`^1.0`) with classic/worker rulesets included from `phpstan.neon.dist`.

### Changed

- **PHP-CS-Fixer**: `fully_qualified_strict_types.import_symbols` enabled (prefer `use` + short names).
- **FrankenPHP-safe env**: `ExportDatabaseCommand` reads `MONGODB_URL` from `$_SERVER` / `getenv()` (not `$_ENV`), so worker mode resets do not hide the variable.
- **Code style**: FQCN → imported short names across commands/services/tests; PHPStan baseline refreshed.
- **Demo aggregate**: Makefile, scripts, and docs target the single remaining demo.

### Removed

- **Demo `symfony7`**: removed from the repository (only **`demo/symfony8`** remains). Bundle compatibility with Symfony 7.x is unchanged.

### Documentation

- **README.md**, **DEMO-FRANKENPHP.md**, **TESTING_COMMANDS.md**, **USAGE.md**, **EXAMPLES_POLYMORPHISM_ANONYMIZE_SERVICE.md**, **UPGRADING.md**: references updated from Symfony 7/8 demos to Symfony 8 only.

---
## [1.0.28] - 2026-07-22

### Added

- **`.githooks/pre-commit`**: lightweight REQ-GIT-001 check before commit (REQ-MAKE-006).
- **`make down-dev`**: stop root compose with `--remove-orphans` (REQ-MAKE-007).
- **`export.timeout`**: configurable subprocess timeout (default 180s) for database export dumps/compression (**REQ-RUNTIME-001**).
- **`symfony/process`**: direct Composer dependency (`^6 || ^7 || ^8`) for timed export subprocesses.

### Changed

- **Coverage**: PHP line coverage raised to **≥99%** (REQ-TEST-003) via extra EmailFaker/DbalHelper tests and removing a redundant `isSafeEnvironment` check after `performChecks()` in `ExportDatabaseCommand`.
- **`KernelParameterBagAdapter`**: legacy Container fallback marked `@codeCoverageIgnore` (unreachable on stock Symfony).
- **`SystemCommandRunner`**: uses Symfony Process with wall-clock and idle timeouts; stops hung dump/compression subprocesses.
- **PHP-CS-Fixer**: comment clarified so the finder clearly includes the test suites (REQ-CS-002).
- **Demos (REQ-DEMO-010)**: `FRANKENPHP_MODE` in Compose/`.env.example` (default `worker`); Symfony 8 demo on FrankenPHP **PHP 8.5**; entrypoint selects Caddyfile from mode; Caddy/PHP timeout hierarchy aligned with `export.timeout`.
- **Demo `release-verify`**: polls HTTP until ready (up to 90s) instead of a fixed short sleep after FrankenPHP recreate.
- **PHPStan**: `phpstan-baseline.neon` regenerated.

### Removed

_(none)_

### Documentation

- **CONFIGURATION.md**, **DEMO-FRANKENPHP.md**, **SECURITY.md**, **README.md**, **UPGRADING.md**, **CONTRIBUTING.md**: `export.timeout`, REQ-RUNTIME-001 timeout hierarchy, and pre-commit hook documented.

---
## [1.0.27] - 2026-07-16

### Changed

- **`check-no-cursor-coauthor.sh`**: uses `git --no-replace-objects` so local `git replace` refs cannot hide Cursor co-author trailers that CI would still see.
- **`strip-cursor-coauthor-from-history.sh`**: refuses a dirty working tree before rewrite; clears local replace refs more reliably.
- **Rector / PHP 8.2**: many final fakers and small services marked `readonly class` (no behavior change); minor test/docblock cleanups.
- **PHPStan**: `phpstan-baseline.neon` regenerated after the readonly refactor.
- **Demo Makefiles** (`symfony7` / `symfony8`): define `COMPOSE` and `SERVICE_PHP` for the shared `update-deps` include; `test-coverage` falls back when demos have no Composer test scripts.
- **Dependencies**: root and demo `composer.lock` refreshed (e.g. PHP CS Fixer).

### Removed

- **`docs/GITLAB_CI.md`**: replaced by GitHub Actions documentation (see below).

### Documentation

- **`docs/GITHUB_CI.md`**: REQ-GIT-001 requirements for GitHub Actions (`git-hygiene`, `fetch-depth: 0`, verify/strip workflow).
- **README.md**, **CONTRIBUTING.md**, **SPEC-DRIVEN-DEVELOPMENT.md**, constitution and Spec Kit baseline: links updated from `GITLAB_CI` to `GITHUB_CI`.

---
## [1.0.26] - 2026-07-15

### Changed

- **`check-no-cursor-coauthor.sh`**: validates bundle repository root (rejects parent monorepo or missing `.git`); detects inline `Co-authored-by: Cursor` trailers in addition to line-start trailers.

### Documentation

- **English-only `docs/`**: policy in **CONTRIBUTING.md** (FR-DOCS-001); **CHANGELOG**, **UPGRADING**, and **GITLAB_CI** entries translated to English.
- **`docs/TEST_COVERAGE_PROPOSAL.md`**: replaces Spanish `PROPUESTA-TESTS-COBERTURA.md` (coverage roadmap).
- **Spec Kit baseline**: [`specs/001-baseline/spec.md`](../specs/001-baseline/spec.md) and [`code-inventory.md`](../specs/001-baseline/code-inventory.md) — FR-FAKER-003, FR-ENUM-001, REQ-GIT-001, FR-DOCS-*, SC-005, maintainer tooling inventory.
- **Constitution** (v1.1.0): English documentation and REQ-GIT-001 principles.
- **SPEC-DRIVEN-DEVELOPMENT.md**: `REQ-GIT-001` and `FR-DOCS-001` in the `REQ-*` table.

---
## [1.0.25] - 2026-07-15

### Added

- **REQ-GIT-001**: `.scripts/strip-cursor-coauthor-from-history.sh` script and `make strip-cursor-coauthor-from-history` target to rewrite history and remove already-published `Co-authored-by: Cursor` trailers.

### Changed

- **`check-no-cursor-coauthor.sh`**: on failure, lists affected commits (hash + subject).

### Documentation

- **`docs/GITLAB_CI.md`**: CI requirements (REQ-GIT-001), example GitLab job, verification and history cleanup.
- **README.md**, **CONTRIBUTING.md**: link to GITLAB_CI and cleanup steps with `strip-cursor-coauthor-from-history`.

---
## [1.0.24] - 2026-07-15

### Added

- **`CODE_OF_CONDUCT.md`**: Contributor Covenant v2.1 for the repository.
- **REQ-GIT-001 (commit hygiene)**: `.scripts/check-no-cursor-coauthor.sh` script, `.githooks/commit-msg` hook that strips `Co-authored-by: Cursor` trailers, `make check-no-cursor-coauthor` target, and verification in `make release-check`.
- **CI**: `git-hygiene` job that fails when history contains Cursor co-author trailers.

### Changed

- **`phpunit.xml.dist`**: coverage exclusions for `AnonymizeCommand`, `AnonymizeService`, and `OrmHelper` (high-volume orchestration covered by integration tests).

### Documentation

- **README.md**: link to Code of Conduct.
- **CONTRIBUTING.md**, **RELEASE.md**: REQ-GIT-001 practices and `make setup-hooks` documented.
- **UPGRADING.md**: section 1.0.24.

---
## [1.0.23] - 2026-07-14

### Added

- **`EmailFaker`**: `ensure_unique` (default `true`), `unique_field` (default `id`), and `unique_separator` (default `.`) options to avoid unique constraint violations on email columns.
- **Tests**: cases in `EmailFakerTest` for uniqueness suffix and custom field.
- **CI / repository**: [CodeRabbit](../.github/workflows/coderabbit.yml) workflow and [`.coderabbit.yaml`](../.coderabbit.yaml) configuration.
- **Spec Kit**: baseline in [`specs/001-baseline/`](../specs/001-baseline/), constitution in [`.specify/`](../.specify/), `speckit-*` skills in [`.cursor/skills/`](../.cursor/skills/); manual in [SPEC-KIT.md](SPEC-KIT.md).

### Changed

- **`AnonymizeService`**: passes the merged row record (original row + values anonymized in the current pass) to all fakers, not only `pattern_based`, `copy`, and `name_fallback` — required for `email` to guarantee per-row uniqueness.
- **`composer.json`**: minimum PHP **8.2** (was 8.1); CI no longer tests PHP 8.1.
- **CI**: `actions/github-script` updated from v7 to v9 in release and sync-releases workflows.
- **Demos**: removed `demo/symfony6`; Symfony 7 and 8 demos remain. Bundle compatibility with Symfony 6.1+ is unchanged.
- **`composer.json`**: `homepage` and `support` URLs point to `nowo-tech/AnonymizeBundle` (Packagist package name unchanged).

### Removed

- **PHP 8.1**: no longer supported; upgrade runtime to PHP 8.2+ before installing this version.
- **Demo symfony6**: removed from the repository (only Symfony 7 and 8 remain).

### Fixed

- **`DatabaseExportService`**: avoids `unlink()` warning after gzip/bzip2 compression when the compressor already removed the source file.

### Documentation

- **FAKERS.md**: `email` faker options documented (`ensure_unique`, `unique_field`, `unique_separator`).
- **README.md**, **INSTALLATION.md**, **SPEC-DRIVEN-DEVELOPMENT.md**, **UPGRADING.md**, **TESTING_COMMANDS.md**, **USAGE.md**: links, Spec Kit guide, and Symfony 7/8 demos updated; PHP 8.2+ requirement.

---
## [1.0.22] - 2026-06-13

### Added

- **PHPStan**: baseline file (`phpstan-baseline.neon`) for level 8 static analysis.
- **README**: CodeRabbit Pull Request Reviews badge.

### Changed

- **Demos**: removed `demo/symfony6`; Symfony 7 and 8 demos remain. Updated aggregate Makefile, scripts, and documentation accordingly.
- **PHPStan**: configuration simplified (level 8 with baseline; Symfony/PHPUnit extensions via extension-installer).
- **`src/` / tests**: static analysis and typing improvements (`readonly` constructor promotion, explicit closure types, `instanceof` guards) — no intentional behavior change.
- **`composer.lock`**: bundle and demo locks synchronized.

### Removed

- **Demo symfony6**: dropped the Symfony 6.1 demo application (bundle compatibility with Symfony 6.1+ is unchanged).

### Documentation

- **demo/README.md**, **docs/DEMO-FRANKENPHP.md**, **docs/USAGE.md**, **docs/TESTING_COMMANDS.md**, **docs/EXAMPLES_POLYMORPHISM_ANONYMIZE_SERVICE.md**: references updated for Symfony 7/8 demos only.

---
## [1.0.21] - 2026-06-11

### Changed

- **Demos (symfony6/7/8)**: `config/bundles.php` — removed duplicate registration of legacy `TwigInspectorBundle` class (`NowoTwigInspectorBundle` remains).
- **Demo symfony6**: `config/routes.yaml` aligned with Symfony 7+ attribute routing format.
- **Demos symfony7/8**: `config/reference.php` updated or added (Flex reference); demo `composer.lock` synchronized.
- **`DbalHelper` / `OrmHelper`**: explicit `use function` imports (PHP CS Fixer; no behavior change).

### Documentation

_(none)_

---
## [1.0.20] - 2026-06-10

### Added

- **`OrmHelper`**: `getDiscriminatorColumnName()` and `resolveDiscriminatorColumnName()` for discriminator mapping (array/object) without ArrayAccess.
- **Documentation**: [SPEC-DRIVEN-DEVELOPMENT.md](SPEC-DRIVEN-DEVELOPMENT.md) — spec-driven flow, user stories, and `REQ-*` anchors for Makefiles/demos.
- **Makefile**: `update-deps` target (REQ-MAKE-008) to update bundle and demo dependencies via shared script.
- **Tests**: cases in `OrmHelperTest` for discriminator column resolution.

### Changed

- **CI**: matrix extended to Symfony **7.4** and **8.1** (PHP 8.1–8.5; exclusions updated).
- **Demos (symfony6/7/8)**: controllers use `ClassMetadata::getColumnName()` and `OrmHelper::getDiscriminatorColumnName()` instead of array access on `FieldMapping`; locks and Symfony 7.4 aligned.
- **`composer.lock`**: bundle and demo dependencies synchronized.
- **README**: Symfony badge updated (6.0+ | 7.4+ | 8.0 | 8.1+).

### Fixed

- **`AnonymizeService`**: discriminator resolution in truncate centralized in `OrmHelper::resolveDiscriminatorColumnName()` (no ArrayAccess on discriminator metadata).

### Documentation

- **SECURITY.md**: clarification on environment checks in commands (`run` / `export-db` vs. others) and primary dev-only defense.

---
## [1.0.19] - 2026-06-10

### Added

- **`OrmHelper`**: static utilities to resolve column names and types from `FieldMapping` without ArrayAccess (ORM 4 ready): `getFieldColumnName()`, `getColumnNameFromFieldMapping()`, `getFieldTypeFromFieldMapping()`.
- **Tests**: `OrmHelperTest`; additional cases in `DbalHelperTest` for `getSchemaObjectName()` (DBAL 4 `getObjectName` and `getName` fallback) and `getConnectionName()`.

### Changed

- **`DbalHelper`**: `getSchemaObjectName()` and new `getConnectionName()` with fallback when the new API returns empty or is unavailable (DBAL 2–4, mocks in tests).

### Fixed

- **Doctrine ORM — FieldMapping / ArrayAccess**: replaced `$fieldMapping['columnName']` and similar access in `AnonymizeService`, `AnonymizeInfoCommand`, and `PreFlightCheckService` with `OrmHelper` (uses `ClassMetadata::getColumnName()` when applicable).
- **Doctrine DBAL — `AbstractAsset::getName()`**: replaced `$column->getName()` in `SchemaService`, `AnonymizeService`, and `GenerateAnonymizedColumnCommand` with `DbalHelper::getSchemaObjectName()`.
- **Doctrine DBAL — `Connection::getName()`**: connection name resolution in `GenerateAnonymizedColumnCommand` centralized in `DbalHelper::getConnectionName()`.
- No Composer requirement changes; compatible with **DBAL ^2.13 || ^3 || ^4** and **ORM ^2.13 || ^3**.

### Documentation

_(none)_

---
## [1.0.18] - 2026-05-07

### Added

- **Repository / GitHub**: issue templates (bug, feature, support), pull request template, [CODEOWNERS](../.github/CODEOWNERS), and [SECURITY](../.github/SECURITY.md) under `.github/`.
- **Tooling**: [`.scripts/php-coverage-percent.sh`](../.scripts/php-coverage-percent.sh) and `make coverage-php-percent` target (and `make help` entry) to read PHP line % from the coverage report.
- **Tests**: additional cases in `DatabaseExportServiceTest` (SQLite when `copy()` fails; `exportMongoDB` branches with output directory, `exec` failure, and missing dump subdirectory) and in `DbalHelperTest` (real Doctrine SQLite platform).

### Changed

- **Composer**: `symfony/*` constraints widened to `^6.0` (was `^6.1`); `composer test` / `test-coverage` use `phpunit --color=always`. **Note**: README still states Symfony **6.1+** as the effective requirement due to `#[Autowire]`.
- **PatternMatcher**: patterns with `|` (OR) are evaluated **before** `%`/`_` wildcards so each alternative can use SQL LIKE matching (more intuitive behavior; tests updated).
- **Repo scripts**: helper commands moved from `scripts/` to [`.scripts/`](../.scripts/) (`test-commands.sh`, `reload-mongodb-fixtures.sh`); documentation and Makefile point to the new paths.
- **Demos (Makefile / docker-compose)**: after `make up`, demo URL is shown using `PORT` from `.env` / `.env.example`; public DNS (8.8.8.8 / 8.8.4.4) added to `php` services to mitigate Docker/WSL resolution failures during `composer install`. `demo/Makefile` groups all three demo URLs on startup.

### Fixed

- **DbalHelper**: SQLite driver detection is case-insensitive on platform name and driver class (`SQLite` vs `Sqlite`), avoiding misclassified SQLite connections.
- **JsonFaker**: explicit import of `JSON_PRESERVE_ZERO_FRACTION` constant for static analysis / strict environments.

### Documentation

- **README**, **docs/DEVELOPMENT.md**, **docs/TESTING_COMMANDS.md**, **docs/SECURITY.md** (and `.github/SECURITY.md`): contribution, security, and testing flows aligned with the current project structure.

---
## [1.0.17] - 2026-03-25

### Fixed

- **JsonFaker**: preserves float precision when encoding schema-generated values using `JSON_PRESERVE_ZERO_FRACTION`, so `json_decode()` returns `float` consistently on PHP 8.5+.
- **GenerateMongoAnonymizedFieldCommand**: during document scan, now skips unreadable PHP files (`is_readable()`), avoiding "Permission denied" warnings and making behavior deterministic across environments.
- **AnonymizationHistoryServiceTest**: makes rebuildIndex test robust against second-boundary flakiness (temporal cutoff).

### Documentation

_(none)_

---

## [1.0.16] - 2026-03-24

### Changed

- **Docker Compose (bundle root and demos)**: MySQL and PostgreSQL are **no longer published on the host** (`ports` removed). PHP, phpMyAdmin, pgAdmin, and other services on the same Compose network still reach them as `mysql:3306` and `postgres:5432`. This avoids common **WSL2 / Docker Desktop** failures when binding host ports (e.g. `forwards/expose` 500) and reduces exposed surface on the workstation. MongoDB in demos may still publish an optional host port for local tools (unchanged).

### Fixed

- **PHPUnit (integration)**: Assertions on Symfony Console output were updated to tolerate **wrapped lines** (e.g. MongoDB warning, “no entities” notes, `.gitignore` note) so `make test-coverage` stays green across terminal widths and CI environments.
- **DbalHelperTest**: No longer configures `Connection::quoteSingleIdentifier` on mocks when that method is **final or static** (Doctrine DBAL 4 / PHP 8.1 CI); the test still exercises the fallback path via `getDatabasePlatform()` throwing.

### Demo

- **composer.lock (symfony6, symfony7, symfony8)**: Synchronized with `composer.json` so **`nowo-tech/twig-inspector-bundle`** (require-dev) is present in the lock file; `composer install` during `make up` no longer fails with “package is not present in the lock file”.

### Documentation

- **README**, **FAKERS.md**, **CONFIGURATION.md**, **ROADMAP.md**: Faker count aligned with `FakerType` — **40** types (including `map`, `utm`, etc.), not 39.
- **README** (Roadmap): Current release **1.0.16**; test/coverage stats remain phrased so numbers do not go stale (1100+ methods; use `composer test` / `make test-coverage` for current figures).
- **TESTING_COMMANDS.md**: Aligned with `scripts/test-commands.sh` — **26** combinations; per-section counts and notes (export has no `--dry-run`; real export runs in demos).
- **README**: Demo script description updated to **26** combinations.
- **demo/README.md** and **demo/symfony6|7|8/README.md**: Document database access via the **internal Compose network** and admin UIs (phpMyAdmin / pgAdmin); **home** Twig templates updated with correct admin ports per demo.

---

## [1.0.15] - 2026-03-16

### Added

- **Command runner abstraction**: New `Nowo\AnonymizeBundle\Service\CommandRunnerInterface` and default implementation `SystemCommandRunner`. `DatabaseExportService` now uses this abstraction so database export logic (MySQL/PostgreSQL/SQLite/MongoDB) is testable without depending on real binaries or host environment.
- **Statistics display service**: New `Nowo\AnonymizeBundle\Service\AnonymizeStatisticsDisplay` extracted from `AnonymizeCommand` to handle statistics rendering and export (tables, JSON/CSV, success rates) with dedicated unit tests.
- **Documentation**: New and expanded docs for configuration, command usage, testing, and demos:
  - `docs/CONFIGURATION.md`, `docs/COMMANDS.md`, `docs/TESTING_COMMANDS.md`, `docs/INSTALLATION.md`, `docs/RECIPE.md`, `docs/FAKERS.md`, and example guides for pattern-based filters and polymorphism (`EXAMPLES_PATTERN_BASED.md`, `EXAMPLES_POLYMORPHISM_ANONYMIZE_SERVICE.md`).
  - `docs/DEMO-FRANKENPHP.md` describes running the demos with FrankenPHP and Caddy (dev images, Caddyfile, PHP ini).
  - `docs/TEST_COVERAGE_PROPOSAL.md`, `docs/ENGRAM.md`, and `docs/ROADMAP.md` expanded with testing and architecture notes.

### Changed

- **DatabaseExportService**: Refactored to delegate all shell command execution (mysqldump/pg_dump/mongodump/tar/gzip/bzip2/zip) to `CommandRunnerInterface`. Behaviour is unchanged for consumers (CLI commands still export databases the same way), but the implementation is now covered by deterministic tests using fake runners.
- **History command**: `AnonymizationHistoryCommand` now delegates statistics rendering of anonymization runs to `AnonymizeStatisticsDisplay`, improving separation of concerns and allowing higher coverage of reporting logic.
- **CI / tooling**:
  - CI workflows now use a consistent `composer update` strategy and ignore `composer.lock` in validation steps where appropriate, while keeping `composer.lock` under version control for reproducible installs.
  - `composer.json` platform PHP version set to `8.1.34` for consistent dependency resolution in CI and local development.
  - `Makefile` and demo `Makefile`s updated to align testing, coverage, and demo verification targets; README updated to reflect the current tooling.

### Fixed

- **Resilience of export and history reporting tests**: The new abstractions and test coverage flush out edge cases around command availability (`tar`, `gzip`, `bzip2`, `zip`) and statistics display. No user-facing API changes, but future regressions are less likely.

### Documentation

- **README.md**: Updated feature list, installation instructions, and links to the expanded documentation set (commands, configuration, usage, testing, demos).
- **UPGRADING.md**: New section “Upgrading to 1.0.15” describing that this is a non-breaking release focused on internal refactors, test coverage and documentation, with no required configuration changes.

---

## [1.0.14] - 2026-02-22

### Added

- **Main Makefile**: New `release-check` target runs pre-release checks: code style (`cs-fix`, `cs-check`), tests with coverage (`test-coverage`), and demo healthchecks (build and verify each demo). Use before creating a tag.
- **Demo Makefiles (symfony6, symfony7, symfony8)**: New targets `release-verify` (healthcheck for the demo), `restart` (down + up), and `build` (build containers). Help text updated for all targets.

### Changed

- **Code style**: PHP CS Fixer fixes applied (no functional change). [CI]

### Fixed

_(none)_

### Documentation

- **docs/RELEASE.md**: Release process (CHANGELOG, UPGRADING, tag, push). **docs/SECURITY.md**: Security policy and reporting.

---

## [1.0.13] - 2026-02-21

### Fixed

- **Custom anonymizer service (anonymizeService)**: When you reference the service by class name (e.g. `#[Anonymize(anonymizeService: MyAnonymizer::class)]`), the bundle resolves it via `$container->get()`. In Symfony, services are private by default and get inlined at compile time, so the bundle can no longer retrieve them by id. **You must declare your custom anonymizer service as `public: true`** in `config/services.yaml` (or equivalent) so the bundle can resolve it. See the demos: `App\Service\SmsNotificationAnonymizerService` is explicitly set to `public: true` in `demo/symfony6`, `demo/symfony7`, and `demo/symfony8`.

### Demo

- **Demo (symfony6, symfony7, symfony8)**: `make install` and `make up` no longer fail with "service php is not running" when the PHP container exits because `vendor/` is missing. Composer is now run with `docker-compose run --rm php composer install` so dependencies install in a one-off container; then `docker-compose up -d php` is run to start the PHP service with the app ready.
- **Demo (symfony6, symfony7, symfony8)**: `SmsNotificationAnonymizerService` is declared with `public: true` in `config/services.yaml` so `nowo:anonymize:run` can resolve the custom anonymizer and process `SmsNotification` without "service has been removed or inlined".
- **Demo (PostgreSQL init)**: The `users` table in `demo/docker/init/postgres/init.sql` now uses columns `first_name`, `last_name`, and `credit_card` (instead of `firstname`, `lastname`, `creditcard`) to match Doctrine's underscore naming strategy. Pre-flight checks for the `postgres` entity manager no longer fail with "Column first_name (from mapping) does not exist". If you already have a Postgres data volume from a previous run, remove it (e.g. `rm -rf demo/symfony8/.data/postgres`) and run `make setup` again so the init script runs with the new schema.

### Documentation

- **UPGRADING.md**: New section "Upgrading to 1.0.13" with the requirement to make custom anonymizer services public when using FQCN, and demo-specific notes (recreate Postgres volume if needed).

---

## [1.0.12] - 2026-02-16

### Added

- **Chunked processing and bounded memory**: `AnonymizeService::anonymizeEntity()` now loads records in chunks of `batch_size` (LIMIT/OFFSET with ORDER BY primary key) instead of loading all rows at once. Memory usage is bounded by the configured batch size. A single `COUNT(*)` query is run once for progress reporting.
- **Transaction per chunk**: All updates for a chunk are committed in one transaction (one commit per chunk instead of per row), improving throughput when using a custom anonymizer or property-based anonymization.
- **EntityAnonymizerServiceInterface**: Two new methods for custom anonymizer services:
  - **`supportsBatch(): bool`** — Return `true` to have the bundle call `anonymizeBatch()` once per chunk; `false` to call `anonymize()` for each record.
  - **`anonymizeBatch(EntityManagerInterface $em, ClassMetadata $metadata, array $records, bool $dryRun): array`** — Receives the full chunk of records and returns a map `record index => (column => new value)`. Only called when `supportsBatch()` returns `true`.

### Changed

- **EntityAnonymizerServiceInterface (breaking)**: The interface now requires three methods: `supportsBatch()`, `anonymize()`, and `anonymizeBatch()`. Existing implementations must add `supportsBatch()` and `anonymizeBatch()`. For record-by-record behavior, return `false` from `supportsBatch()` and implement `anonymizeBatch()` e.g. by delegating to `anonymize()` per record (see demos and USAGE.md).

### Fixed

_(none)_

### Documentation

- **CONFIGURATION.md**: `batch_size` description updated to state that it limits rows loaded per query (memory) and that one transaction is committed per chunk (performance).
- **USAGE.md**: Section "Anonymizing via a custom service" updated with the three interface methods and the record-by-record vs batch behaviour.

---

## [1.0.11] - 2026-02-17

### Fixed

- **UtmFaker**: For types `campaign`, `term`, and `content`, `min_length` and `max_length` are now enforced again after applying the output format (snake_case, kebab-case, lowercase, etc.). Formatting can shorten the string (e.g. lowercase removes underscores), so the final value now respects the requested length. Fixes flaky test `testGenerateContentWithMinMaxLength` when the formatted value was shorter than `min_length`.
- **Tests / CI**: `testConfigureDefinesOptions` no longer uses `Application::add()` (not available in all Symfony Console versions used in CI). The test only instantiates the command and reads its definition; options are registered in `configure()` called from the parent constructor.

---

## [1.0.10] - 2026-02-17

### Changed

- **`anonymizeService` without `#[AnonymizeProperty]`**: When an entity has only `#[Anonymize(anonymizeService: '...')]` and no property with `#[AnonymizeProperty]`, the command now processes it and calls the custom service for each record instead of skipping with "No properties found". You can use a custom anonymizer service without defining any property-level attributes. [USAGE.md](USAGE.md) updated to state that no `#[AnonymizeProperty]` is required when using only `anonymizeService`.

### Fixed

- **Tests**: `testConfigureDefinesOptions` no longer asserts the `-e` shortcut for `--entity` (removed in 1.0.9 to avoid conflict with Symfony's `--env`).

---

## [1.0.9] - 2026-02-16

### Fixed

- **DI / FakerFactory**: `AnonymizeService` and `PreFlightCheckService` now receive `FakerFactory` via explicit injection (`@nowo_anonymize.faker_factory`) in the bundle's `services.yaml`, so the container builds correctly when the app (or the bundle's autowiring pattern) excludes `FakerFactory` from autowiring. Fixes "Cannot autowire service ... argument \$fakerFactory needs an instance of FakerFactory but this type has been excluded".
- **Synthetic kernel**: Commands and services no longer use the `kernel` service (synthetic until boot). They use the `kernel.project_dir` parameter or `getParameter('kernel.project_dir')` where available, with fallback to `getcwd()`. Fixes "The 'kernel' service is synthetic, it needs to be set at boot time" in runtimes such as FrankenPHP. Affected: `AnonymizeCommand`, `ExportDatabaseCommand`, `AnonymizationHistoryCommand`, `GenerateMongoAnonymizedFieldCommand`, `DatabaseExportService`, `KernelParameterBagAdapter`.
- **Console option conflict**: The `--entity` option no longer uses the `-e` shortcut, to avoid conflict with Symfony's global `--env` (`-e`). Use `--entity` only.

### Documentation

- **Demo Makefiles**: All three demos (symfony6, symfony7, symfony8) aligned: same targets and help text, `cache-clear` target added, `update-bundle` runs full `cache:clear` (with warmup). Symfony 6 keeps `update-symfony` in help and as a target.

---

## [1.0.8] - 2026-02-17

### Added

- **`nowo:anonymize:run`**: New `--entity` option to process only the given entity class name(s). Can be used multiple times. Useful to test a single entity, its `anonymizeService` or event listeners. See [COMMANDS.md](COMMANDS.md).
- **FakerFactory**: Public alias `nowo_anonymize.faker_factory` for injection in app services. [CONFIGURATION.md](CONFIGURATION.md) now includes a section "Using FakerFactory in your own services" explaining that services depending on `FakerFactory` must be registered only in dev/test (where the bundle is loaded) to avoid "no such service exists" when the container is built.

### Fixed

- **Tests**: DateFaker future-date assertion now compares by date string (avoids timezone/midnight flakiness). AnonymizeCommand entity-filter test updated for DBAL `Result` return type and ORM metadata mocks.

## [1.0.7] - 2026-02-16

### Fixed

- **Doctrine DBAL 4 / PHP 8.1 CI**: Identifier quoting now uses the database platform when available, so the bundle works with DBAL 4 where `Connection::quoteSingleIdentifier` may be final or static and not mockable. `DbalHelper::quoteIdentifier()` prefers `$connection->getDatabasePlatform()->quoteSingleIdentifier()` first, then falls back to connection-level quoting or driver-aware manual quoting. No change for end users; tests were updated to mock the platform instead of the connection so CI passes on PHP 8.1 with DBAL 4.

## [1.0.6] - 2026-02-17

### Fixed

- **PostgreSQL / AnonymizeService**: The `anonymized` column (boolean) is now written with SQL literals `TRUE`/`FALSE` on PostgreSQL instead of `1`/`0`, fixing `SQLSTATE[42804]: Datatype mismatch: column "anonymized" is of type boolean but expression is of type integer`. MySQL and other platforms continue to use `1`/`0`. Detection uses `DbalHelper::getDriverName()` (pgsql) for compatibility across DBAL versions.

### Documentation

- **UPGRADING.md**: Standardized section headings to "Migration Steps" (was mixed with "Upgrade Steps"). Renamed duplicate "Upgrading to 1.0.0 (Initial Release)" to "Installing the bundle (first-time install)" for clarity.
- **ROADMAP.md**: Vision, adoption strategy (Phases A–C), and four pillars for community adoption; Implementation Priority aligned with adoption milestones.

## [1.0.5] - 2026-02-16

### Added

- **Anonymization via custom service (`anonymizeService`)**: Entity-level option to delegate anonymization to a service instead of `AnonymizeProperty` attributes.
  - New parameter on `#[Anonymize]`: `anonymizeService` (string, service id). When set, the bundle calls this service for each record instead of applying property-based anonymization.
  - New interface: `Nowo\AnonymizeBundle\Service\EntityAnonymizerServiceInterface` with method `anonymize(EntityManagerInterface $em, ClassMetadata $metadata, array $record, bool $dryRun): array` (returns column => value for updates).
  - Useful for polymorphic entities (different logic per subtype), API-based anonymization, or complex rules. Documented in USAGE.md and CONFIGURATION.md.
  - Demos: `SmsNotification` uses `SmsNotificationAnonymizerService` in all demo projects (symfony6, symfony7, symfony8).

- **Truncate by discriminator (polymorphic entities)**: When an entity uses Doctrine inheritance (STI/CTI) and `truncate: true`, the bundle now deletes only rows for that entity's discriminator value instead of truncating the whole table.
  - Detection is automatic via `inheritanceType`, `discriminatorColumn`, and `discriminatorValue` in metadata.
  - No extra configuration: normal entities still get full table truncate; polymorphic entities get `DELETE FROM table WHERE discriminator_column = value`.
  - When loading records for anonymization, the query is also restricted by discriminator so only rows of that subtype are processed.

### Changed

- **AnonymizeService**: Constructor accepts optional `ContainerInterface $container` to resolve `anonymizeService` by id. Required when any entity uses `anonymizeService` (bundle wiring provides it when available).

### Documentation

- **USAGE.md**: New section "Anonymizing via a custom service (anonymizeService)" with interface and example; truncation section extended with "Polymorphic entities (STI/CTI)".
- **CONFIGURATION.md**: `#[Anonymize]` syntax updated with `anonymizeService` and polymorphic truncate behavior.
- **Demo folders**: References updated from `demo-symfony6/7/8` to `symfony6/7/8` in docs and scripts where applicable.

### Demo

- **Notification CRUD (symfony6, 7, 8)**: Fixed breadcrumb route `notification_index_index` → `notification_index` in `_breadcrumbs.html.twig` (use `_route`, `listRoute`/`indexRoute`/`routePrefix`, and entityName fallback for Notifications). Notification index/show templates now pass `listRoute: 'notification_index'` and `routePrefix: 'notification'` with `only` to avoid context leakage. All three demos aligned (same breadcrumb logic and notification includes).

### Fixed

- **Doctrine ORM 3 compatibility**: `AnonymizeService::getDiscriminatorForTruncate()` now accepts both array (ORM 2.x) and `DiscriminatorColumnMapping` object (ORM 3.x) for `discriminatorColumn` metadata. Tests use `DiscriminatorColumnMapping` when available.
- **UtmFaker**: `generateCampaign()` now enforces `min_length` and `max_length` in all code paths (predefined patterns and random words); previously a single short word could yield a campaign shorter than `min_length`.
- **AnonymizeTest**: `testAnonymizePropertiesArePublic` now uses `property_exists()` instead of `isset()` so nullable properties (e.g. `truncate_order`) are correctly reported as present.

## [1.0.4] - 2026-02-04

### Added

- **Map Faker**: New faker type for value substitution ("if value is X, put Y")
  - Options: `map` (required, associative array `original_value => replacement_value`), `default` (optional; if omitted, unmapped values are left as-is).
  - Use case: anonymize status/role fields by mapping each original value to a fixed replacement (e.g. `active` → `status_a`, `inactive` → `status_b`).
  - Registered as `map` in `FakerType` and `FakerFactory`. Documented in `FAKERS.md`.
  - Tests: `MapFakerTest`. Demo: `FakerTypeExample` entity with `status` field in all demos (Symfony 6, 7, 8).

- **Demos: AnonymizePropertySubscriber**: Example listener for `AnonymizePropertyEvent`
  - Dispatched before each property is anonymized; allows pre-processing (e.g. migrate files from Amazon S3 to another storage before replacing the field).
  - Declared with `#[AsEventListener(event: AnonymizePropertyEvent::class)]` (Symfony 6.3+).
  - Located in `demo/*/src/EventSubscriber/AnonymizePropertySubscriber.php` with commented S3 migration example.

- **Tests: AnonymizePropertyListenerTest**: Tests for the listener pattern on `AnonymizePropertyEvent`
  - Covers: listener no-op, `setAnonymizedValue()`, `setSkipAnonymization()`, reading `getRecord()`.

### Changed

- **FakerFactory**: Match keys now use `FakerType::CONSTANT->value` instead of string literals for consistency with the enum and easier maintenance.

### Fixed

- **UtmFaker**: `generateTerm()` now enforces `min_length` and `max_length`; previously a single short word could yield a result shorter than `min_length` (e.g. 2 chars when min was 5).

### Documentation

- Map faker already documented in `FAKERS.md`. Event listener example with `AsEventListener` in `USAGE.md`.

## [1.0.3] - 2026-02-04

### Added

- **excludePatterns / includePatterns: array value (OR for one field)**  
  Pattern values can be an array of strings; the record matches if the field value matches any option.
  - Example: `'email' => ['%@nowo.tech', 'operador@example.com']` — exclude when email matches any option.
  - Same syntax for `includePatterns`. Backward compatible: string values (and `|` within string) still work.

- **excludePatterns / includePatterns: multiple configs (OR between configs)**  
  You can pass a list of pattern sets; the record is excluded (or included) when **any** config matches.
  - Example: `[ ['role' => 'admin', 'email' => '%@nowo.tech'], ['status' => 'deleted'], ['id' => '<=100'] ]` — exclude when (config1) OR (config2) OR (config3).
  - Within each config all fields are AND; between configs the logic is OR.
  - Same for `includePatterns`. Documented in CONFIGURATION.md and USAGE.md.

- **Demos: bundle from repo**  
  Demos now use the bundle code from the repository via path repository (`/bundles`) when run with Docker, so you can test local changes (e.g. new excludePatterns) without publishing. See `demo/README.md`.

### Changed

- **ProtectedUser demo**  
  Uses the new multiple-configs syntax for `excludePatterns` (list of configs) for clearer examples.

- **UserAccount demo**  
  Uses array value for `excludePatterns` on email: `'email' => ['%@visitor.com', '%@internal.com']`.

- **PatternMatcher**  
  Supports pattern value as string or array (OR), and patterns as single config or list of configs (OR between configs).

- **AnonymizeService**  
  Uses `getPatternFieldNames()` so entity/property patterns work correctly when using list of configs (all field names collected for query building).

- **PreFlightCheckService**  
  Validates both array values and list-of-configs for `includePatterns` and `excludePatterns`.

### Documentation

- **CONFIGURATION.md**: "Array of options" and "Multiple configs (OR between sets)" with examples.
- **USAGE.md**: Examples 4 (array value) and 5 (multiple configs).
- **EXAMPLES_PATTERN_BASED.md**: excludePatterns with array of options.
- **demo/README.md**: "Bundle code from the repo" explains path repo usage.

## [1.0.2] - 2026-01-27

### Added

- **Table Truncation Support**: Added `truncate` and `truncate_order` options to `#[Anonymize]` attribute
  - Tables can now be emptied (truncated) before anonymization
  - `truncate_order` allows controlling the order of truncation for tables with dependencies
  - Tables without explicit order are truncated alphabetically after those with orders
  - Automatic handling of foreign key constraints (MySQL, PostgreSQL, SQLite)
  - Support for dry-run mode to preview truncation
  - New demo entities: `TempData`, `CacheData`, `LogEntry` demonstrating truncation scenarios
  - New demo fixtures: `TempDataFixtures` (8 records), `CacheDataFixtures` (6 records), `LogEntryFixtures` (10 records) for testing truncation functionality

## [1.0.1] - 2026-01-27

### Added

- **New Faker: UTM Faker**: Generate anonymized UTM (Urchin Tracking Module) parameters for marketing campaign tracking
  - Supports all UTM parameter types: `source`, `medium`, `campaign`, `term`, and `content`
  - Multiple format options: `snake_case`, `kebab-case`, `camelCase`, `lowercase`, `PascalCase`
  - Custom lists support: `custom_sources`, `custom_mediums`, `custom_campaigns`
  - Prefix and suffix options for generated values
  - Configurable min/max length for campaign, term, and content types
  - Predefined common sources (google, facebook, twitter, linkedin, etc.)
  - Predefined common mediums (cpc, email, social, organic, etc.)
  - Predefined campaign patterns (spring_sale, product_launch, etc.)
  - Registered as `utm` faker type in `FakerType` enum
  - Comprehensive test coverage: 25 tests with multiple assertions
  - Perfect for anonymizing marketing campaign tracking data while maintaining realistic parameter formats

- **Example Custom Faker**: Reference implementation for creating custom faker services
  - Located at `src/Faker/Example/ExampleCustomFaker.php`
  - Comprehensive example demonstrating best practices for custom fakers
  - Shows how to preserve original values (useful for testing events)
  - Demonstrates accessing other fields from the current record
  - Shows how to access related entities using EntityManager
  - Includes extensive documentation with code examples
  - Perfect reference for users creating their own custom fakers
  - Can be copied and adapted for project-specific needs
  - Comprehensive test coverage: 13 tests with 26+ assertions

- **Demo: CustomFakerExample Entity**: New example entity demonstrating `ExampleCustomFaker` usage
  - Shows how to use custom faker services with `preserve_original` option
  - Demonstrates accessing record fields and custom options
  - Includes comprehensive fixtures with 5 records covering various scenarios
  - Available in all demo projects (Symfony 6, 7, 8)
  - Perfect reference for understanding custom faker implementation

- **Demo: MarketingCampaign Entity**: New example entity demonstrating `UtmFaker` usage
  - Shows how to use UTM faker for all parameter types (source, medium, campaign, term, content)
  - Demonstrates different formats (snake_case, kebab-case)
  - Shows custom sources and length constraints
  - Includes comprehensive fixtures with 8 records covering various UTM scenarios
  - Available in all demo projects (Symfony 6, 7, 8)
  - Perfect reference for anonymizing marketing campaign data

- **Documentation**: Enhanced documentation for custom fakers and UTM faker
  - Added comprehensive section in `USAGE.md` about custom service fakers
  - Detailed examples showing how to use `ExampleCustomFaker` as reference
  - Complete documentation for UTM faker with all options and examples
  - Updated `FAKERS.md` with UTM faker description and custom faker reference
  - All examples include multiple use cases and edge cases

### Changed

- **Total Faker Types**: Increased from 38 to 39 fakers
  - Added `utm` for generating anonymized UTM parameters
  - Added `ExampleCustomFaker` as reference implementation (not counted in total, but available)

- **Test Coverage**: Improved test coverage
  - Added comprehensive tests for `UtmFaker` (25 tests)
  - Added comprehensive tests for `ExampleCustomFaker` (13 tests, 26+ assertions)
  - All tests passing successfully

### Technical Details

- **FakerFactory**: Updated to support UTM faker
  - Added service registration for `utm` faker
  - Added direct instantiation fallback for `utm` faker
  - Integrated with existing faker infrastructure

- **FakerType Enum**: Updated to include UTM faker
  - Added `UTM = 'utm'` case to enum
  - Maintains type safety and IDE autocompletion

## [1.0.0] - 2026-01-24

### Added

- **Demo: ProtectedUser Entity**: New comprehensive example entity demonstrating `excludePatterns` at entity level
  - Shows how to exclude entire records from anonymization when fields match specific patterns
  - Demonstrates multiple exclusion patterns working together:
    - Email pattern matching: `'email' => '%@visitor.com'`
    - Role-based exclusion: `'role' => 'admin'`
    - ID range exclusion: `'id' => '<=100'`
    - Status-based exclusion with OR operator: `'status' => 'archived|deleted'`
  - Includes comprehensive fixtures with 25+ records covering all exclusion scenarios
  - Demonstrates edge cases (records matching multiple exclusion patterns)
  - Available in all demo projects (Symfony 6, 7, 8)
  - Perfect reference for understanding entity-level pattern filtering

- **Documentation**: Enhanced documentation for entity-level `excludePatterns`
  - Clarified how `excludePatterns` work at entity level to exclude entire records
  - Added comprehensive examples in `ProtectedUser` entity
  - Updated usage examples to show multiple exclusion patterns

### Changed

- **Demo Coverage**: Improved demo coverage for pattern-based filtering
  - Existing demos (Order, Employee, Customer) already demonstrate `excludePatterns`
  - New `ProtectedUser` demo provides comprehensive multi-pattern examples
  - All demos include detailed comments in fixtures explaining exclusion logic

### Documentation

- Enhanced examples showing how to exclude records based on multiple criteria
- Clarified the difference between entity-level and property-level pattern filtering
- Added comprehensive use cases for `excludePatterns` at entity level

## [0.0.29] - 2026-01-24

### Added

- **New Faker: Pattern-Based Faker**: Constructs values from other fields with pattern extraction
  - Perfect for fields derived from other fields that need to preserve patterns (e.g., username from email with number suffix)
  - Extracts a pattern from the original value and appends it to the anonymized source field value
  - Options: `source_field` (required), `pattern` (regex), `pattern_replacement`, `separator`, `fallback_faker`, `fallback_options`
  - Example: `['source_field' => 'email', 'pattern' => '/(\\(\\d+\\))$/']` preserves number in parentheses
  - Automatically receives the full record with already anonymized values
  - Registered as `pattern_based` faker type
  - Comprehensive test coverage: 13 tests with 26 assertions

- **New Faker: Copy Faker**: Copies values from other fields
  - Perfect for fields that should be identical after anonymization (e.g., email and emailCanonical)
  - Simply copies the anonymized value from the source field
  - Options: `source_field` (required), `fallback_faker`, `fallback_options`
  - Example: `['source_field' => 'email']` copies anonymized email value
  - Automatically receives the full record with already anonymized values
  - Registered as `copy` faker type
  - Comprehensive test coverage: 9 tests with 19 assertions

- **Demo: UserAccount Entity**: New example entity demonstrating `copy` and `pattern_based` fakers together
  - Shows how to use `copy` to make `emailCanonical` same as `email`
  - Shows how to use `pattern_based` to construct `username` from `email` while preserving pattern
  - Includes comprehensive fixtures with 10 records
  - Demonstrates complete workflow: email → username (with pattern) → usernameCanonical (same) → emailCanonical (copy)
  - Available in all demo projects (Symfony 6, 7, 8)

- **Documentation**: Enhanced documentation with comprehensive examples
  - Added `EXAMPLES_PATTERN_BASED.md` with detailed examples of `pattern_based` and `copy` fakers
  - Updated `USAGE.md` with complete examples showing `pattern_based` and `copy` working together
  - Updated `FAKERS.md` with descriptions of new fakers
  - All examples include multiple use cases and edge cases

### Changed

- **Total Faker Types**: Increased from 35 to 37 fakers
  - Added `pattern_based` for constructing values from other fields with pattern extraction
  - Added `copy` for copying values from other fields

- **Test Coverage**: Improved test coverage
  - **Total tests**: 788 tests with 2166 assertions (increased from 766 tests)
  - **Code coverage metrics**:
    - Classes: 67.69% (44/65)
    - Methods: 75.61% (186/246)
    - Lines: 61.79% (1942/3143)
  - Added comprehensive tests for `pattern_based` faker (13 tests, 26 assertions)
  - Added comprehensive tests for `copy` faker (9 tests, 19 assertions)
  - All tests passing successfully

### Technical Details

- **AnonymizeService**: Enhanced to support `pattern_based` and `copy` fakers
  - Modified to pass merged record (original + anonymized values) to these fakers
  - Ensures `source_field` contains the anonymized value if it was processed earlier
  - Maintains correct processing order based on `weight` attribute

- **FakerFactory**: Updated to support new faker types
  - Added service registration for `pattern_based` and `copy` fakers
  - Added direct instantiation fallback for both fakers
  - Integrated with existing faker infrastructure

## [0.0.28] - 2026-01-23

### Added

- **Nullable Option for All Fakers**: Added support for generating `null` values with configurable probability
  - New options: `nullable` (bool) and `null_probability` (0-100)
  - Works with all faker types
  - Useful for simulating optional fields and creating more realistic anonymized datasets
  - Example: `['nullable' => true, 'null_probability' => 30]` generates null 30% of the time
  - When a value is determined to be null, it bypasses faker generation and sets the field to `null` directly
  - Preserves null values during type conversion to prevent null from being converted to empty strings

- **Preserve Null Option for All Fakers**: Added support for preserving null values (skip anonymization when original is null)
  - New option: `preserve_null` (bool)
  - Works with all faker types
  - If `preserve_null` is `true` and the original value is `null`, the field is skipped (not anonymized)
  - If `preserve_null` is `true` and the original value has a value, it is anonymized normally
  - Useful for anonymizing only fields that have values, leaving nulls unchanged
  - Example: `['preserve_null' => true]` - only anonymizes if the field has a value
  - Takes precedence over `nullable` option when original value is null

- **New Faker: DNI/CIF/NIF Faker**: Spanish identification number anonymization
  - Supports DNI (8 digits + 1 letter), CIF (1 letter + 7 digits + 1 letter/digit), and NIF formats
  - Auto-detects type from original value if available
  - Optional formatting with separators (e.g., `12345678-A` or `A-1234567-4`)
  - Generates valid identification numbers with proper checksum validation
  - Options: `type` (dni/cif/nif/auto), `formatted` (bool)
  - Example: `#[AnonymizeProperty(type: 'dni_cif', options: ['type' => 'auto', 'formatted' => false])]`

- **New Faker: Name Fallback Faker**: Handles nullable related name fields
  - Perfect for entities with multiple name fields (e.g., `name` and `firstname`) where one can be nullable
  - Ensures data consistency: if one field has value and the other is null, generates a random value for the null field
  - Automatically uses the full database record to check related field values
  - Options: `fallback_field` (required), `gender` (male/female/random), `locale_specific` (bool)
  - Example: `#[AnonymizeProperty(type: 'name_fallback', options: ['fallback_field' => 'firstname'])]`
  - Behavior:
    - If current field is null but related field has value → generates random name
    - If current field has value → anonymizes normally
    - If both are null → generates random name
    - If both have values → anonymizes both normally

- **New Faker: HTML Faker**: Generates anonymized HTML content with lorem ipsum
  - Perfect for anonymizing email signatures, HTML templates, and HTML content
  - Supports multiple types: `signature` (email signature-like), `paragraph`, `list`, `mixed`
  - Generates valid HTML with lorem ipsum text while maintaining realistic structure
  - Options: `type`, `include_links`, `include_styles`, `min_paragraphs`, `max_paragraphs`, `min_list_items`, `max_list_items`
  - Signature type includes name, title, company, contact info with optional links and styles
  - Example: `#[AnonymizeProperty(type: 'html', options: ['type' => 'signature', 'include_links' => true])]`

- **Demo: Person Entity**: New example entity demonstrating `name_fallback` faker
  - Shows how to handle nullable related name fields
  - Includes comprehensive fixtures covering all use cases:
    - Both fields have values
    - Only `name` has value (firstname is null)
    - Only `firstname` has value (name is null)
    - Both fields are null
  - Available in all demo projects (Symfony 6, 7, 8)

- **Demo: EmailSignature Entity**: New example entity demonstrating `html` faker
  - Shows how to anonymize email signatures and HTML email bodies
  - Includes comprehensive fixtures with realistic email signatures
  - Demonstrates different HTML faker types (signature, paragraph)
  - Available in all demo projects (Symfony 6, 7, 8)

- **Demo: Contact Entity**: New example entity demonstrating `nullable` and `preserve_null` options
  - Shows how to use `nullable` with `null_probability` to generate null values with configurable probability
  - Shows how to use `preserve_null` to skip anonymization when original value is null
  - Includes comprehensive fixtures with 8 records covering all use cases
  - Demonstrates both options working together with different faker types
  - Available in all demo projects (Symfony 6, 7, 8)

### Changed

- **Total Faker Types**: Increased from 32 to 35 fakers
  - Added `dni_cif` for Spanish identification numbers
  - Added `name_fallback` for nullable related name fields
  - Added `html` for HTML content with lorem ipsum (perfect for email signatures)

- **Test Coverage**: Improved test coverage
  - **Total tests**: 766 tests with 2121 assertions (increased from 726 tests)
  - **Code coverage metrics**:
    - Classes: 68.25% (43/63)
    - Methods: 75.42% (181/240)
    - Lines: 61.29% (1884/3074)
  - Added comprehensive tests for `nullable` and `preserve_null` options
  - All tests passing successfully

## [0.0.27] - 2026-01-21

### Improved

- **Test Coverage**: Significantly improved code coverage across the entire bundle
  - Added comprehensive test suites for multiple components
  - **Total tests**: 726 tests with 2011 assertions (increased from 660 tests)
  - **Code coverage metrics**:
    - Classes: 73.33% (44/60) - 44 classes with 100% coverage
    - Methods: 75.89% (170/224)
    - Lines: 59.57% (1731/2906)
  - All tests passing successfully

- **Command Tests**: Added comprehensive test coverage for commands
  - `GenerateAnonymizedColumnCommand`: 9 new tests covering instantiation, configuration, execution scenarios
  - `ExportDatabaseCommand`: 9 new tests covering command structure, formatBytes, getParameterBag
  - `GenerateMongoAnonymizedFieldCommand`: 12 new tests covering script generation, file output, project root detection
  - `AnonymizationHistoryCommand`: Enhanced test coverage

- **Attribute Tests**: Complete test coverage for attribute classes
  - `Anonymize`: 6 tests covering all constructor parameters and property access
  - `AnonymizeProperty`: 9 tests covering all faker types, options, and property access
  - Both attribute classes now have 100% code coverage

- **Faker Tests**: Enhanced test coverage for faker classes
  - `HashPreserveFaker`: 4 additional tests for preserve_format edge cases (long hashes, float/integer values)
  - `EnumFaker`: 4 additional tests for weighted value selection, zero weights, small weights, locale support
  - `JsonFaker`: 4 additional tests for object type with zero depth, number type, random structure edge cases
  - `DbalHelper`: 6 additional tests for quoteIdentifier and getDriverName edge cases

- **Service Tests**: Enhanced test coverage for core services
  - `AnonymizeService`: Additional tests for buildQueryWithRelationships with duplicate patterns
  - `AnonymizeStatistics`: Enhanced tests for formatDuration edge cases
  - `PatternMatcher`: Additional edge case tests
  - `PreFlightCheckService`: Comprehensive test coverage improvements
  - `EnvironmentProtectionService`: Complete test coverage
  - `DatabaseExportService`: Enhanced test coverage

- **Event Tests**: Complete test coverage for all event classes
  - `AnonymizePropertyEvent`: All getters, setters, and skip functionality tested
  - `BeforeAnonymizeEvent`: Complete test coverage
  - `AfterAnonymizeEvent`: Complete test coverage
  - `BeforeEntityAnonymizeEvent`: Complete test coverage
  - `AfterEntityAnonymizeEvent`: Complete test coverage
  - All event classes now have 100% code coverage

- **Trait Tests**: Complete test coverage for AnonymizableTrait
  - 7 tests covering all methods and edge cases
  - 100% code coverage achieved

- **Enum Tests**: Complete test coverage for enum classes
  - `FakerType`: All enum cases tested
  - `SymfonyService`: All constants tested
  - Both enum classes now have 100% code coverage

- **Dependency Injection Tests**: Complete test coverage
  - `AnonymizeExtension`: All methods tested
  - `Configuration`: Complete test coverage
  - Both classes now have 100% code coverage

- **Bundle Tests**: Complete test coverage for AnonymizeBundle
  - `getContainerExtension` method fully tested
  - 100% code coverage achieved

### Fixed

- **PasswordFaker**: Fixed intermittent test failures
  - Ensured guaranteed inclusion of special characters and numbers when options are enabled
  - Improved password generation algorithm for deterministic character type inclusion

- **PatternMatcher**: Fixed TypeError with non-string values
  - Added type check before calling `str_starts_with()` to prevent errors with boolean values

- **AnonymizeStatistics**: Fixed CSV export with empty properties
  - Only includes property header when there are actual properties to report

- **Test Robustness**: Improved test reliability
  - Fixed multiple test failures related to mocking final classes
  - Improved test assertions for edge cases
  - Enhanced test data generation for better coverage

## [0.0.26] - 2026-01-21

### Fixed

- **AnonymizeService**: Fixed boolean and null value handling in SQL UPDATE queries
  - Boolean `false` values were incorrectly converted to empty string `''` instead of `'0'`
  - Boolean `true` values now correctly converted to `'1'`
  - `null` values now correctly converted to SQL `NULL` (unquoted)
  - Resolves `SQLSTATE[HY000]: General error: 1366 Incorrect integer value: '' for column 'is_active'` error
  - Affects MySQL `tinyint` columns and other boolean-type columns

### Changed

- **Demo Projects**: Enhanced Symfony 6 demo Makefile
  - Added `update-symfony` command to help migrate from Symfony 6.0 to 6.1+
  - Updated help text to reflect Symfony 6.1+ requirement
  - Improved documentation for bundle installation process

## [0.0.25] - 2026-01-21

### Fixed

- **Services Configuration**: Fixed FakerFactory autowiring error
  - `FakerFactory` was excluded from autowiring pattern but needed by `AnonymizeService` and `PreFlightCheckService`
  - Now explicitly registered in `services.yaml` with locale parameter
  - Resolves "Cannot autowire service AnonymizeService: argument FakerFactory has been excluded" error

## [0.0.24] - 2026-01-21

### Changed

- **Services Configuration**: Simplified `services.yaml` using autowiring pattern
  - Replaced explicit faker definitions with autowiring pattern and `exclude`
  - Reduced configuration from ~165 lines to ~95 lines (42% reduction)
  - All fakers now use `#[Autowire('%nowo_anonymize.locale%')]` attribute
  - Requires Symfony 6.1+ (already documented requirement)
  - More maintainable and cleaner configuration

- **Documentation**: Complete documentation update for Symfony 6.1+ requirement
  - Updated all documentation files to consistently state Symfony 6.1+ requirement
  - Added requirement notes to all major documentation files
  - Updated demo projects documentation
  - Fixed inconsistencies in demo composer.json files

### Fixed

- **Demo Projects**: Fixed Symfony version inconsistencies
  - Updated `demo-symfony6/composer.json` to use `^6.1` for all Symfony dependencies
  - Updated `debug-bundle` and `web-profiler-bundle` to `^6.1`
  - Updated Symfony Flex `require` to `6.1.*`
  - Updated demo README files to reflect Symfony 6.1+ requirement

## [0.0.23] - 2026-01-21

### Added

- **Standardized Faker API**: All fakers now receive `original_value` parameter
  - `FakerInterface` updated to document `original_value` as standard parameter
  - All fakers receive the original database value automatically
  - Enables more intelligent fakers that can use original values when needed
  - Improves versatility and extensibility for custom fakers

- **Improved PreFlightCheckService**: Enhanced column existence checking
  - Now queries actual database columns instead of relying solely on Doctrine mapping
  - Case-insensitive matching for better compatibility
  - More informative error messages showing available columns
  - Helps identify mapping issues (e.g., firstname vs firstName)

### Changed

- **Symfony Version Requirement**: Minimum Symfony version increased to 6.1+
  - Required for `#[Autowire]` attribute support in constructor parameters
  - All fakers now use `#[Autowire('%nowo_anonymize.locale%')]` attribute
  - Symfony 6.0 is no longer supported
  - Updated `composer.json`, documentation, and demo projects

- **AnonymizeService**: Always passes `original_value` to all fakers
  - Standardized API: all fakers receive `original_value` automatically
  - Backward compatibility: `hash_preserve` and `masking` still support `value` key
  - Fakers can use or ignore the original value as needed

- **HashPreserveFaker and MaskingFaker**: Support both `original_value` and `value`
  - Accept `original_value` (standard) or `value` (backward compatibility)
  - Prioritize `original_value` if available

### Fixed

- **PreFlightCheckService**: Fixed column name detection
  - Now queries actual database schema instead of relying on mapping
  - Better error messages with column suggestions
  - Case-insensitive matching for database compatibility

## [0.0.22] - 2026-01-21

### Fixed

- **Symfony 6.1+ Compatibility**: Fixed services.yaml configuration error
  - Removed autowiring pattern with `exclude` (incompatible with Symfony 6.0, now requires 6.1+)
  - Explicitly defined all 28 fakers that require `locale` parameter
  - Resolved error: "Argument #1 ($resource) must be of type string, array given"
  - Services configuration now works correctly in Symfony 6.1+, 7.0, and 8.0

## [0.0.21] - 2026-01-21

### Added

- **DbalHelper Enhancement**: New `getDriverName()` method for DBAL compatibility
  - Provides cross-version compatibility for getting database driver names
  - Supports DBAL 2.x and 3.x with multiple fallback strategies
  - Extracts driver name from platform class, connection params, or defaults to 'pdo_mysql'
  - Used by `ExportDatabaseCommand` and `DatabaseExportService` for better compatibility

- **Demo UI Improvements**: Enhanced navigation and visual consistency
  - Added breadcrumbs navigation to all CRUD pages (index, show, new, edit)
  - Standardized anonymized badge display with icons and consistent colors
  - Created reusable `_breadcrumbs.html.twig` and `_anonymized_badge.html.twig` components
  - All 156 templates across 3 demos now have consistent navigation and badges

- **MongoDB Fixtures**: Improved fixture loading and data generation
  - Enhanced `load-fixtures.js` script with better error handling
  - Created `scripts/reload-mongodb-fixtures.sh` script for manual fixture reloading
  - Improved `entrypoint.sh` for better MongoDB container detection
  - All 5 MongoDB collections now have sample data (125 documents per demo)

### Fixed

- **HashPreserveFaker**: Fixed "requires a 'value' option" error
  - `AnonymizeService` now automatically passes the original value to `HashPreserveFaker`
  - No need to manually specify `value` option in `#[AnonymizeProperty]` attributes
  - Resolved error when anonymizing entities with `hash_preserve` faker type
  - Affects `SystemLog` entity and any entity using `hash_preserve` faker

- **ExportDatabaseCommand**: Fixed DBAL compatibility error
  - Replaced `$connection->getDriver()->getName()` with `DbalHelper::getDriverName()`
  - Resolved "Call to undefined method Driver::getName()" error in Symfony 6.1+/7.0
  - Improved compatibility across different Doctrine DBAL versions
  - `DatabaseExportService` also updated to use the new helper method

### Changed

- **AnonymizeService**: Enhanced faker option handling
  - Automatically injects original value for `hash_preserve` faker type
  - Maintains backward compatibility with existing configurations
  - Improves developer experience by reducing required configuration

- **Demo Templates**: Standardized UI components
  - All anonymized badges now use consistent styling (green check for anonymized, gray X for not anonymized)
  - Bootstrap Icons used for visual clarity
  - Breadcrumbs follow consistent pattern: Home > Entity (connection) > Current Page

## [0.0.20] - 2026-01-20

### Added

- **DbalHelper**: New static helper class for DBAL operations
  - Created `DbalHelper::quoteIdentifier()` static method for database identifier quoting
  - Compatible with both DBAL 2.x and 3.x versions
  - Can be used from anywhere without instantiation
  - Centralized location for DBAL compatibility methods

- **AbstractCommand**: New base class for all bundle commands
  - Provides common functionality for all commands
  - Includes wrapper method for `quoteIdentifier()` for command convenience
  - All 6 commands now extend from `AbstractCommand`

- **Testing Infrastructure**: Added testing script and documentation
  - Created `scripts/test-commands.sh` script for automated command testing
  - Added `docs/TESTING_COMMANDS.md` guide for testing all commands
  - Script supports testing in all three demo applications (Symfony 6, 7, 8)

### Changed

- **Code Refactoring**: Improved code organization and reusability
  - Moved `quoteIdentifier()` logic to static `DbalHelper` class
  - All commands now extend `AbstractCommand` instead of `Command` directly
  - `AnonymizeService` now uses `DbalHelper::quoteIdentifier()` directly
  - Eliminated code duplication across commands and services
  - Replaced `Command::SUCCESS/FAILURE` with `self::SUCCESS/FAILURE` for consistency

### Fixed

- **PreFlightCheckService**: Fixed `getEntityManager()` method call error
  - `ClassMetadata` does not have `getEntityManager()` method
  - Updated `checkColumnExistence()` to receive `EntityManagerInterface` as parameter
  - Resolved error: "Call to undefined method Doctrine\ORM\Mapping\ClassMetadata::getEntityManager()"

- **DBAL Compatibility**: Fixed `quoteSingleIdentifier()` compatibility issues
  - Added fallback for DBAL versions that don't have `quoteSingleIdentifier()` method
  - Supports DBAL 2.x (`quoteIdentifier`) and DBAL 3.x (`quoteSingleIdentifier`)
  - Manual fallback with backticks for maximum compatibility

## [0.0.19] - 2026-01-20

### Added

- **Demo Improvements**: Enhanced demo applications with better navigation and user experience
  - Added "Back to List" links in all form pages (new.html.twig and edit.html.twig) for better navigation
  - Added missing links in home page for EmailSubscription, SystemLog, and all MongoDB collections
  - Added SQLite connection links in sidebar navigation for all ORM entities
  - Improved consistency across all three demo applications (Symfony 6, 7, and 8)

### Fixed

- **Demo Navigation**: Fixed missing `connection` parameter in home page links
  - EmailSubscription and SystemLog links now correctly include the `connection` parameter
  - All home page links now follow the same pattern as other entities (MySQL, PostgreSQL, SQLite)
  - Resolved routing error: "Some mandatory parameters are missing ("connection") to generate a URL"

## [0.0.18] - 2026-01-20

### Fixed

- **Symfony 6.1+ Compatibility**: Fixed compatibility issue
  - Moved command help text from `#[AsCommand]` attribute parameter to `setHelp()` method in `configure()`
  - The `help` parameter in `#[AsCommand]` is only available from Symfony 6.1+
  - All commands now use `setHelp()` for maximum compatibility (Symfony 6.1+, 7.0, 8.0)
  - Affected commands: `AnonymizeCommand`, `AnonymizationHistoryCommand`, `ExportDatabaseCommand`, `AnonymizeInfoCommand`, `GenerateAnonymizedColumnCommand`, `GenerateMongoAnonymizedFieldCommand`

- **DatabaseExportService Configuration**: Fixed autowiring issue for `DatabaseExportService`
  - Service now explicitly configured in `services.yaml` with all required parameters
  - Excluded from automatic autowiring to prevent parameter resolution issues
  - All parameters (`outputDir`, `filenamePattern`, `compression`, `autoGitignore`) now correctly resolved from bundle configuration

- **UsernameFaker Overflow Warning**: Fixed PHP warning for float-to-int conversion
  - Limited `remainingLength` to maximum 9 to prevent overflow when calculating `pow(10, n)`
  - Prevents warning: "The float ... is not representable as an int, cast occurred"
  - `pow(10, 9) = 1,000,000,000` is safe for int representation in PHP

- **TextFakerTest Flaky Test**: Improved test robustness for Faker randomness
  - Test now runs 10 iterations to account for Faker's random word generation
  - More lenient assertions that handle Faker's occasional generation of fewer words than requested
  - Test verifies minimum word count across iterations rather than single assertion

## [0.0.17] - 2026-01-20

### Added

- **Interactive Mode**: Step-by-step confirmation prompts for anonymization
  - New `--interactive` or `-i` option for the `nowo:anonymize:run` command
  - Summary display before starting anonymization
  - Confirmation prompts for each entity manager
  - Confirmation prompts for each entity before processing
  - Shows entity details (table name, property count) in interactive mode
  - Verbose mode shows property details (faker types) in interactive prompts
  - Allows selective processing of entity managers and entities
  - Improves safety and user control during anonymization

- **Enhanced Reporting**: Improved statistics and export capabilities
  - New `--stats-csv` option to export statistics to CSV format
  - Success rate calculation and display (global and per-entity)
  - Enhanced statistics tables with success rate column
  - CSV export includes: global statistics, entity statistics, and property statistics
  - Improved statistics display with more detailed metrics
  - CSV format suitable for spreadsheet analysis and reporting
  - Configurable output directory for statistics via `stats_output_dir` configuration
  - Relative file paths automatically use configured output directory
  - Absolute paths are used as-is for maximum flexibility

- **Database Export Command**: Export databases to files with optional compression
  - New `nowo:anonymize:export-db` command for exporting databases
  - Supports MySQL (mysqldump), PostgreSQL (pg_dump), SQLite (file copy), and MongoDB (mongodump)
  - Configurable output directory and filename patterns with placeholders
  - Compression support: gzip, bzip2, zip (auto-detects available tools)
  - Automatic `.gitignore` management to exclude export directory
  - Selective export: export specific connections or all connections
  - Configurable via bundle configuration (`nowo_anonymize.export.*`)
  - Filename pattern placeholders: `{connection}`, `{database}`, `{date}`, `{time}`, `{format}`
  - Command-line options for overriding configuration
  - Detailed export summary with file sizes and success/failure counts

- **Configuration Enhancements**:
  - New `stats_output_dir` configuration option for statistics export directory
  - New `export` configuration section for database export settings
  - All command help text moved to `#[AsCommand]` attributes for better organization
  - Symfony Flex recipe updated with all new configuration options

- **Anonymization History**: Track and manage anonymization runs
  - New `nowo:anonymize:history` command to view and manage anonymization history
  - Automatic saving of anonymization run metadata after each execution
  - List all anonymization runs with filtering options (limit, connection)
  - View detailed information about specific runs
  - Compare two anonymization runs side-by-side
  - Cleanup old runs to manage storage
  - History stored in JSON format with index file for quick access
  - Configurable history directory via `history_dir` configuration option
  - Includes metadata: environment, PHP version, Symfony version, command options
  - Comparison shows differences in entities processed, updated, and duration

## [0.0.16] - 2026-01-20

### Added

- **Relationship Patterns Support**: Patterns can now reference related entities using dot notation
  - Support for relationship patterns in `includePatterns` and `excludePatterns` (e.g., `'type.name' => '%HR'`)
  - Automatic SQL JOIN construction for relationship patterns
  - Works with all pattern operators: comparison (`>`, `<`, `=`, etc.), SQL LIKE (`%`), and OR (`|`)
  - Supports `ManyToOne` and `OneToOne` relationships
  - Example: `#[Anonymize(includePatterns: ['type.name' => '%HR', 'status' => 'completed'])]`
  - The bundle automatically detects relationship patterns and builds appropriate SQL queries with LEFT JOINs
  - PatternMatcher updated to access nested relationship values
  - Documented in `docs/USAGE.md` and `docs/CONFIGURATION.md`

- **Demo: Type Entity and Relationship Example**: New example demonstrating relationship patterns
  - Created `Type` entity (id, name, description) in all demo projects
  - Added `ManyToOne` relationship from `Order` to `Type`
  - Updated `Order` entity with relationship pattern example: `['type.name' => '%HR']`
  - Created `TypeFixtures` with 7 types (HR, HR Management, Sales, IT, Marketing, Finance, Operations)
  - Updated `OrderFixtures` to include type relationships
  - Applied to all demo projects (Symfony 6, 7, 8)

### Improved

- **Demo: MongoDB CRUD Navigation**: Enhanced menu navigation in all demo projects
  - Added MongoDB section to sidebar menu in `base.html.twig`
  - "User Activities (MongoDB)" link now visible in navigation menu
  - Better integration of MongoDB CRUD with other entity CRUDs
  - Applied to all demo projects (Symfony 6, 7, 8)

## [0.0.15] - 2026-01-20

### Added

- **MongoDB Field Migration Command**: New command to generate MongoDB scripts for adding `anonymized` field
  - `nowo:anonymize:generate-mongo-field`: Generate JavaScript scripts (compatible with mongosh) to add `anonymized` field
  - Supports `--scan-documents` to automatically detect MongoDB document classes with `#[Anonymize]` attribute
  - Supports `--collection` option to manually specify collection names
  - Supports `--database` option to specify target database
  - Generates scripts that use `updateMany()` to add `anonymized: false` to existing documents
  - Output can be saved to file with `--output` option
  - Complements the existing SQL migration command (`nowo:anonymize:generate-column-migration`)
  - Documented in `docs/COMMANDS.md` and `README.md`

### Improved

- **Demo: Enhanced CRUD Navigation**: Updated home page in all demo projects to show all available CRUDs
  - Added links for Product, Order, Invoice, Employee entities across all SQL connections (MySQL, PostgreSQL, SQLite)
  - All CRUD interfaces now accessible from home page
  - Better organization of CRUD links by entity type
  - Applied to all demo projects (Symfony 6, 7, 8)

- **Demo: MongoDB Scripts**: Improved MongoDB fixture scripts
  - Updated scripts to use current database connection (already connected via mongosh)
  - Better comments explaining script usage
  - Applied to all demo projects (Symfony 6, 7, 8)

## [0.0.14] - 2026-01-20

### Added

- **Pattern Matching Enhancement**: PatternMatcher now supports multiple values with `|` (OR) operator
  - Allows matching multiple values in a single pattern (e.g., `'status' => 'inactive|unsubscribed'`)
  - Supports SQL LIKE patterns with `%` wildcard combined with OR operator
  - Useful for complex pattern matching scenarios
  - Example: `includePatterns: ['email' => '%@test-domain.com|%@example.com|%@demo.local']`

- **Demo: EmailSubscription Entity**: New entity demonstrating comprehensive pattern-based anonymization
  - Shows how to anonymize emails based on domain patterns
  - Demonstrates conditional anonymization based on status
  - Includes ~50 fixture records covering all pattern combinations
  - Examples of all pattern types: domain matching, status-based conditions, date conditions
  - Applied to all demo projects (Symfony 6, 7, 8)

- **Demo: MongoDB Infrastructure**: Added MongoDB support to all demo projects
  - MongoDB 7.0 service added to docker-compose.yml in all demos
  - Mongo Express added for MongoDB management (ports: 8088/8087/8086)
  - MongoDB connection variables (MONGODB_URL) configured
  - Entrypoint scripts updated to wait for MongoDB readiness
  - Sample document (`UserActivity`) prepared for when bundle supports MongoDB ODM
  - Dockerfiles updated with mongodb-tools
  - Healthchecks configured for MongoDB
  - MongoDB fixtures script (`load-fixtures.js`) loads 30 user activities automatically
  - MongoDB CRUD interface (`/mongodb/user-activity`) for viewing and managing documents
  - `anonymized` field added to MongoDB documents (similar to `AnonymizableTrait` in ORM entities)
  - Applied to all demo projects (Symfony 6, 7, 8)

- **Demo: SQLite Support**: Added SQLite database support to all demo projects
  - SQLite connection configured in doctrine.yaml
  - File-based database at `var/data/anonymize_demo.sqlite`
  - pdo_sqlite extension added to Dockerfiles
  - Automatic setup in entrypoint scripts
  - Same entities and fixtures as MySQL/PostgreSQL
  - Applied to all demo projects (Symfony 6, 7, 8)

### Fixed

- **Entity-Level Pattern Filtering**: Fixed issue where entity-level `includePatterns`/`excludePatterns` were not applied
  - Patterns from `#[Anonymize]` attribute are now correctly applied before processing records
  - Ensures entities like `Order` and `Customer` filter records correctly based on entity-level patterns
  - Example: `Order` now correctly only processes records with `status='completed'` and `id>5`

- **Service Registration**: Fixed `CustomReferenceFaker` service registration in demos
  - Now uses `#[Autoconfigure(public: true)]` attribute instead of explicit YAML configuration
  - More declarative and consistent with bundle patterns
  - Applied to all demo projects (Symfony 6, 7, 8)

- **EventDispatcher Injection**: Fixed optional EventDispatcher injection compatibility
  - Changed from `@?event_dispatcher` to full interface name for better compatibility
  - Prevents configuration loading errors

- **SystemLog Fixtures**: Added missing fixtures for `SystemLog` entity in all demo projects
  - Ensures `SystemLog` table exists and has data for anonymization testing
  - Applied to all demo projects (Symfony 6, 7, 8)

### Improved

- **Demo Coverage**: Enhanced demo fixtures with comprehensive test cases
  - EmailSubscription fixtures expanded to ~50 records
  - Covers all pattern combinations: domain matching, status conditions, with/without backup emails, with/without notes
  - All source types represented: website, newsletter, promotion, partner
  - Different date ranges for comprehensive testing

## [0.0.13] - 2026-01-19

### Added

- **Enhanced Existing Fakers**: Improved IbanFaker, AgeFaker, NameFaker, and SurnameFaker
  - `IbanFaker`: Added `valid` and `formatted` options
  - `AgeFaker`: Added `distribution` (uniform/normal), `mean`, and `std_dev` options
  - `NameFaker`: Added `gender` (male/female/random) and `locale_specific` options
  - `SurnameFaker`: Added `gender` and `locale_specific` options for API consistency
  - All improvements backward compatible

- **New Fakers**: Added 3 new faker types (Phase 2 - Data Preservation Strategies)
  - `HashPreserveFaker`: Deterministic anonymization using hash functions
    - Maintains referential integrity (same input → same output)
    - Options: `algorithm` (md5/sha1/sha256/sha512), `salt`, `preserve_format`, `length`
    - Use cases: When you need to maintain referential integrity
  - `ShuffleFaker`: Shuffle values within a column while maintaining distribution
    - Preserves statistical properties
    - Options: `values` (required), `seed` (for reproducibility), `exclude`
    - Use cases: When statistical properties must be preserved
  - `ConstantFaker`: Replace with constant value
    - Options: `value` (required, can be any type including null)
    - Use cases: Null out sensitive data or replace with fixed values
  - All new fakers registered in FakerType enum and FakerFactory
  - Total fakers available: 32 (29 from v0.0.12 + 3 new)
  - Comprehensive test coverage for all new fakers

- **Pre-flight Checks**: Comprehensive validation before anonymization execution
  - Database connectivity validation
  - Entity existence validation
  - Column existence validation
  - Faker type and options validation
  - Pattern validation (include/exclude)
  - Clear error messages for all validation failures
  - Integrated in `AnonymizeCommand` before processing
  - New `PreFlightCheckService` for centralized validation

- **Progress Bars**: Visual progress indicators for anonymization process
  - Real-time progress bars using Symfony Console ProgressBar
  - Shows percentage, elapsed time, and estimated time
  - Displays current status message
  - Updates every 1% of progress
  - Option `--no-progress` to disable progress bars
  - Compatible with `--stats-only` mode
  - Progress callback system in `AnonymizeService`

- **Enhanced Environment Protection**: Improved safety checks
  - New `EnvironmentProtectionService` for comprehensive environment validation
  - Validates environment (dev/test only)
  - Validates debug mode
  - Validates configuration files (detects production config)
  - Validates bundle registration in `bundles.php`
  - Clear error messages with actionable guidance
  - Integrated in both `AnonymizeCommand` and `GenerateAnonymizedColumnCommand`

- **Debug and Verbose Modes**: Enhanced output options
  - `--verbose, -v`: Increase verbosity of messages
  - `--debug`: Enable debug mode with detailed information
  - Shows detailed entity information in verbose mode
  - Shows property details, patterns, and options in debug mode
  - Shows pre-flight check information
  - Shows total records per table
  - Shows property statistics after processing
  - Compatible with Symfony Console verbosity system

- **Info Command**: New command to display anonymizer information
  - `nowo:anonymize:info`: Display information about anonymizers
  - Shows location of each anonymizer (entity and property)
  - Shows configuration (faker type, options, patterns)
  - Shows execution order (based on weight)
  - Shows statistics about how many records will be anonymized
  - Options: `--connection`, `--locale`

- **Event System**: Symfony events for extensibility
  - `BeforeAnonymizeEvent`: Dispatched before anonymization starts
  - `AfterAnonymizeEvent`: Dispatched after anonymization completes
  - `BeforeEntityAnonymizeEvent`: Dispatched before processing each entity
  - `AfterEntityAnonymizeEvent`: Dispatched after processing each entity
  - `AnonymizePropertyEvent`: Dispatched before anonymizing each property
  - Allows listeners to modify anonymized values or skip anonymization
  - Supports event listeners and subscribers
  - EventDispatcher is optional (works without it)

- **Demo Coverage**: Complete faker examples in all demos
  - New `SystemLog` entity demonstrating all remaining fakers
  - Demonstrates: password, ip_address, mac_address, uuid, hash, coordinate, color, boolean, numeric, file, json, text, enum, country, language, hash_preserve, shuffle, constant
  - All 32 fakers now have examples in demos (100% coverage)
  - Updated in all demo projects (Symfony 6, 7, 8)

### Improved

- **Services Configuration**: Optimized `services.yaml` for better maintainability
  - Removed 32 redundant explicit alias definitions
  - Aliases now created automatically from `#[AsAlias]` attributes
  - Fakers without locale parameter use `#[Autoconfigure(public: true)]` attribute
  - Reduced YAML from 89 to 52 lines (35% reduction)
  - More declarative configuration in PHP classes

- **Demo Templates**: Enhanced conditional display of anonymized column
  - Column `anonymized` now displayed conditionally in all list views
  - Only shown when column exists in database (checked via `SchemaService`)
  - Visual indicators: ✓ Yes (green) for anonymized, ✗ No (gray) for not anonymized
  - Updated in all 18 templates across Symfony 6, 7, and 8 demos
  - Prevents errors when column doesn't exist

- **Code Quality**: Improved service registration
  - Fakers use `#[Autoconfigure(public: true)]` instead of YAML configuration
  - Configuration moved from YAML to PHP attributes (more maintainable)
  - Consistent pattern across all fakers

- **Command Options**: Enhanced command-line interface
  - Better error messages and warnings
  - More informative output in verbose/debug modes
  - Improved user experience with progress indicators

- **Safety**: Enhanced protection against accidental production execution
  - Multiple layers of environment validation
  - Configuration file validation
  - Clear warnings and error messages

- **Developer Experience**: Better debugging and monitoring
  - Detailed information in debug mode
  - Progress tracking for long-running operations
  - Comprehensive validation feedback

- **Tests**: Enhanced test coverage for improved fakers
  - 216 tests, 512 assertions - All passing
  - Comprehensive tests for all enhanced faker options

## [0.0.12] - 2026-01-19

### Added

- **New Fakers**: Added 15 new faker types (Phase 1 completion - 100%)
  - **Phase 1 continued (9 fakers)**: `PasswordFaker`, `IpAddressFaker`, `MacAddressFaker`, `UuidFaker`, `HashFaker`, `CoordinateFaker`, `ColorFaker`, `BooleanFaker`, `NumericFaker`
  - **Phase 1 final (6 fakers)**: `FileFaker`, `JsonFaker`, `TextFaker`, `EnumFaker`, `CountryFaker`, `LanguageFaker`
  - All new fakers registered in FakerType enum and FakerFactory
  - Total fakers available: 29 (8 original + 21 new)
  - Phase 1 of roadmap: 100% complete (21/21 fakers implemented)
  - Comprehensive test coverage for all new fakers

### Improved

- **EmailFaker**: Enhanced with new options
  - `domain`: Custom domain option
  - `format`: 'name.surname' or 'random' format option
  - `local_part_length`: Control local part length
  - Backward compatible with existing usage

- **PhoneFaker**: Enhanced with new options
  - `country_code`: Specific country code option (e.g., '+34')
  - `format`: 'international' or 'national' format option
  - `include_extension`: Include phone extension option
  - Backward compatible with existing usage

- **CreditCardFaker**: Enhanced with new options
  - `type`: 'visa', 'mastercard', 'amex', or 'random' option
  - `valid`: Generate valid Luhn numbers option
  - `formatted`: Include spaces/dashes in card number option
  - Backward compatible with existing usage

- **Tests**: Added comprehensive test suites for all new and enhanced fakers
  - 187 tests executed
  - 435 assertions
  - All tests pass

- **Documentation**: Updated README, CONFIGURATION, ROADMAP, and UPGRADING guides
  - Phase 1 marked as 100% complete
  - All new fakers documented
  - Enhanced faker options documented

- **Service Registration**: Fixed MaskingFaker service registration issue

## [0.0.11] - 2026-01-19

### Added

- **New Fakers**: Added 6 new faker types (Phase 1 implementation)
  - `AddressFaker`: Generate anonymized street addresses with country, format, and postal code options
  - `DateFaker`: Generate anonymized dates with min/max date, format, and type (past/future/between) options
  - `UsernameFaker`: Generate anonymized usernames with length, prefix, suffix, and number options
  - `UrlFaker`: Generate anonymized URLs with scheme, domain, and path options
  - `CompanyFaker`: Generate anonymized company names with type (corporation/llc/inc) and suffix options
  - `MaskingFaker`: Partial masking of sensitive data with preserve_start, preserve_end, mask_char options
  - All new fakers registered in FakerType enum and FakerFactory
  - Total fakers available: 14 (8 original + 6 new)

- **Demo Enhancements**: Added 4 new entities and fixtures
  - `Product` entity: Demonstrates name, url, date fakers (10 products)
  - `Order` entity: Demonstrates service, address, date, email fakers with patterns (13 orders)
  - `Invoice` entity: Demonstrates masking, company, iban, service fakers (8 invoices)
  - `Employee` entity: Demonstrates username, date, company fakers with exclusion patterns (12 employees)
  - All entities include `AnonymizableTrait` for anonymization tracking
  - Comprehensive fixtures with realistic test data

- **Custom Service Faker**: Added example service in demos
  - `CustomReferenceFaker`: Example service implementing FakerInterface
  - Demonstrates how to create custom anonymizers
  - Used in Customer and Order entities
  - Available in all demo projects (Symfony 6, 7, 8)

### Improved

- **Demo Projects**: Synchronized all demo projects (Symfony 6, 7, 8)
  - Expanded fixtures: 20 users and 25 customers in all demos
  - Added 4 new entities (Product, Order, Invoice, Employee) with fixtures
  - Updated controllers to use SchemaService for anonymized column detection
  - Updated templates with anonymized column alerts and conditional display
  - Added underscore naming strategy to Doctrine configuration
  - Updated bundle version to v0.0.11 in all demos
  - Added complete CRUD interfaces for all entities (Product, Order, Invoice, Employee)
  - Updated navigation menu with all entities organized by categories
  - Added anonymization field alerts in all entity list views
  - Consistent functionality across all Symfony versions
  - Total entities in demos: 6 (User, Customer, Product, Order, Invoice, Employee)
  - Total fixtures in demos: 6 (UserFixtures, CustomerFixtures, ProductFixtures, OrderFixtures, InvoiceFixtures, EmployeeFixtures)

## [0.0.10] - 2026-01-19

### Fixed

- **Doctrine DBAL Compatibility**: Replaced deprecated `quoteIdentifier()` with `quoteSingleIdentifier()`
  - Updated `AnonymizeService` to use `quoteSingleIdentifier()` (4 occurrences)
  - Updated `GenerateAnonymizedColumnCommand` to use `quoteSingleIdentifier()` (2 occurrences)
  - Updated demo controllers to use `quoteSingleIdentifier()` (4 occurrences)
  - Fixes deprecation warnings in Doctrine DBAL 3.x
  - Maintains backward compatibility with Doctrine DBAL 2.x

## [0.0.9] - 2026-01-19

### Fixed

- **AnonymizeService**: Fixed quote() method to handle integer values
  - Convert values to string before quoting in UPDATE queries
  - Fixes error when anonymizing entities with integer IDs
  - Handles both ID columns and update values correctly

- **Demo PostgreSQL Compatibility**: Fixed column name issues
  - Added explicit column names for PostgreSQL compatibility
  - Added underscore naming strategy to Doctrine configuration
  - Ensures consistent column naming across MySQL and PostgreSQL

### Improved

- **Demo Fixtures**: Expanded demo data for better testing
  - UserFixtures: Increased from 5 to 20 users
  - CustomerFixtures: Increased from 8 to 25 customers
  - Added edge cases: null optional fields, age limits (18, 100)
  - Better demonstration of inclusion/exclusion patterns
  - More diverse data scenarios for comprehensive testing

## [0.0.8] - 2026-01-19

### Fixed

- **GitHub Release Workflow**: Fixed release creation to mark as latest
  - Added `make_latest: !isPrerelease` parameter to `createRelease` call
  - New releases are now automatically marked as latest
  - Ensures consistency between release creation and update workflows

### Improved

- **Documentation**: Enhanced upgrade guide
  - Added complete upgrade instructions for v0.0.7
  - Updated compatibility table with all versions
  - Improved documentation consistency

## [0.0.7] - 2026-01-19

### Added

- **SchemaService**: New service for checking database schema information
  - `hasAnonymizedColumn()` method to check if anonymized column exists
  - `hasColumn()` generic method to check any column existence
  - Service is autowired and available for dependency injection
  - Comprehensive test coverage with 8 test cases

### Changed

- **Demo Controllers**: Refactored to use SchemaService
  - Removed duplicate `hasAnonymizedColumn()` method from controllers
  - Controllers now inject SchemaService via dependency injection
  - Improved code organization and reusability

### Fixed

- **Demo Templates**: All texts translated to English
  - Alert messages now in English
  - Consistent language across all demo templates

### Improved

- **Documentation**: Enhanced demo README with anonymized column tracking
  - Added information about `AnonymizableTrait`
  - Added instructions for generating migrations
  - Complete documentation of anonymized column feature

## [0.0.6] - 2026-01-19

### Fixed

- **Symfony 8 Compatibility**: Fixed doctrine-bundle version constraint
  - Updated `doctrine/doctrine-bundle` constraint from `^2.8` to `^2.8 || ^3.0`
  - Symfony 8 requires doctrine-bundle 3.x
  - Maintains backward compatibility with Symfony 6/7 (doctrine-bundle 2.x)
  - Demo projects updated to handle missing `anonymized` column gracefully
  - Controllers now check column existence before using it to prevent SQL errors

## [0.0.5] - 2026-01-19

### Changed

- **Doctrine Bundle Compatibility**: Improved compatibility with Symfony 8
  - Updated `doctrine/doctrine-bundle` constraint from `^2.15` to `^2.8`
  - Allows broader compatibility across Symfony 6, 7, and 8
  - Symfony Flex can now resolve compatible versions automatically

- **Demo Projects**: Updated demo configurations
  - Symfony 8 demo now uses `dev-main` for bundle development
  - Improved dependency resolution for Symfony 8 compatibility
  - Removed explicit constraints that conflicted with Symfony 8

## [0.0.4] - 2026-01-19

### Added

- **Anonymized Column Tracking**: Added functionality to track anonymization status in database
  - `AnonymizableTrait`: Trait that adds an `anonymized` boolean field to entities
  - `nowo:anonymize:generate-column-migration` command: Generates SQL migrations to add the `anonymized` column
  - `AnonymizeService`: Automatically sets `anonymized = true` when a record is anonymized
  - Automatic column detection: Checks if the `anonymized` column exists before updating
  - Demo examples: All demo entities (User, Customer) now use `AnonymizableTrait`

### Changed

- **AnonymizeService**: Enhanced to detect and update `anonymized` column
  - Checks if entity uses `AnonymizableTrait` before setting the flag
  - Verifies column existence in database schema before updating
  - Sets `anonymized = true` automatically during anonymization process

## [0.0.3] - 2026-01-19

### Added

- **Comprehensive Test Suite**: Added unit tests for all Faker classes and services
  - Tests for EmailFaker, NameFaker, SurnameFaker, PhoneFaker, IbanFaker, CreditCardFaker
  - Tests for FakerFactory with all faker types
  - Tests for ServiceFaker with different service implementations
  - Comprehensive tests for PatternMatcher with all operators
  - Total: 51 tests with 119 assertions

- **Faker Services**: Registered all fakers as Symfony services
  - All fakers are now singleton services with locale injection
  - Fakers can be injected directly where needed
  - Better integration with Symfony dependency injection

- **Service Aliases**: Added `#[AsAlias]` attributes to all faker classes
  - Modern Symfony 6.3+ approach for service aliases
  - Aliases defined directly in classes
  - Cleaner services.yaml configuration

- **Demo Projects**: Added WebProfilerBundle to all demo projects
  - Symfony WebProfilerBundle for development debugging
  - Available in dev and test environments

### Changed

- **ContainerInterface Usage**: Unified to PSR-11 standard
  - All services now use `Psr\Container\ContainerInterface`
  - Removed Symfony-specific ContainerInterface usage
  - More portable and standard-compliant

- **FakerFactory**: Updated to use services from container
  - Tries to get fakers from service container first
  - Falls back to direct instantiation if container is not available
  - Uses alias IDs defined via `#[AsAlias]` attributes

### Fixed

- **ServiceFaker Autowiring**: Fixed autowiring error for ServiceFaker
  - Added `#[Exclude]` attribute to prevent automatic service registration
  - ServiceFaker is created dynamically by FakerFactory
  - Excluded from services.yaml resource registration

## [0.0.2] - 2026-01-19

### Fixed

- **Autowiring Configuration**: Fixed ContainerInterface autowiring issue
  - Added alias for `Symfony\Component\DependencyInjection\ContainerInterface` to `@service_container`
  - Added alias for `Psr\Container\ContainerInterface` to `@service_container`
  - Optimized services configuration to use autowiring whenever possible
  - Removed manual service configuration in favor of autowiring

### Changed

- **Services Configuration**: Optimized `services.yaml` to maximize autowiring
  - Simplified service definitions
  - Removed unnecessary manual configurations
  - All services now use autowiring by default

## [0.0.1] - 2026-01-19

### Added

- **Initial Release**: Complete database anonymization functionality for Symfony
  - Attribute-based entity and property configuration (`#[Anonymize]` and `#[AnonymizeProperty]`)
  - Automatic entity discovery across multiple Doctrine connections
  - Support for multiple database types (MySQL, PostgreSQL)
  - Comprehensive Faker integration with custom types
  - Weight-based processing order
  - Pattern matching for selective anonymization
  - Statistics collection and reporting
  - Dry-run mode for safe testing
  - Development-only bundle with built-in environment protection

- **Bundle Structure**:
  - `Nowo\AnonymizeBundle` namespace
  - Dependency injection configuration
  - Service definitions with autowiring
  - Console command for anonymization
  - Symfony Flex recipe for automatic setup

- **Attributes**:
  - `#[Anonymize]` - Mark entities for anonymization
  - `#[AnonymizeProperty]` - Configure property anonymization with type, weight, and patterns

- **Faker Types**:
  - `EmailFaker` - Generate anonymized email addresses
  - `NameFaker` - Generate anonymized first names
  - `SurnameFaker` - Generate anonymized last names
  - `AgeFaker` - Generate anonymized ages with configurable ranges
  - `PhoneFaker` - Generate anonymized phone numbers
  - `IbanFaker` - Generate anonymized IBAN codes
  - `CreditCardFaker` - Generate anonymized credit card numbers
  - `ServiceFaker` - Use custom services for anonymization

- **Services**:
  - `AnonymizeService` - Core anonymization logic
  - `PatternMatcher` - Pattern matching for inclusion/exclusion
  - `FakerFactory` - Factory for creating faker instances
  - `AnonymizeStatistics` - Statistics collection and reporting

- **Commands**:
  - `nowo:anonymize:run` - Main anonymization command with options:
    - `--connection` - Process specific connections
    - `--dry-run` - Test mode without making changes
    - `--batch-size` - Configure batch processing size
    - `--locale` - Set Faker locale
    - `--stats-json` - Export statistics to JSON
    - `--stats-only` - Show only statistics summary

- **Security Features**:
  - Built-in environment validation (dev/test only)
  - Automatic command failure in production environments
  - Configuration file created in `config/packages/dev/` by default

- **Demo Projects**: Created three independent demo projects for different Symfony versions
  - `symfony6` - Demo with Symfony 6.1+, MySQL and PostgreSQL connections
  - `symfony7` - Demo with Symfony 7.0, MySQL and PostgreSQL connections
  - `symfony8` - Demo with Symfony 8.0, MySQL and PostgreSQL connections
  - Each demo includes:
    - Docker Compose with both database types (MySQL and PostgreSQL)
    - Complete Symfony setup with Nginx and PHP-FPM
    - Example entities (User, Customer) with anonymization attributes
    - CRUD interfaces for managing entities
    - DoctrineFixturesBundle for loading sample data
    - phpMyAdmin and pgAdmin for database visualization
    - Makefile for easy management
    - Comprehensive documentation

- **Development Tools**:
  - Docker setup for development
  - Makefile with common development commands
  - PHP-CS-Fixer configuration (PSR-12)
  - PHPUnit configuration with coverage
  - GitHub Actions CI/CD workflows (ci.yml, release.yml, sync-releases.yml)

- **Documentation**:
  - Comprehensive README.md with usage examples
  - INSTALLATION.md guide
  - CONFIGURATION.md guide
  - CHANGELOG.md (this file)
  - UPGRADING.md guide
  - PHP Doc comments in English for all classes, methods, and properties
  - Demo project documentation

### Changed

- N/A - Initial release

### Fixed

- N/A - Initial release

### Deprecated

- N/A - Initial release

### Removed

- N/A - Initial release

### Security

- **Development-Only Bundle**: Bundle is restricted to dev/test environments only
  - Command automatically fails if executed in production
  - Bundle registration restricted to dev/test in Symfony Flex recipe
  - Configuration file created in `config/packages/dev/` by default
  - All documentation includes security warnings
