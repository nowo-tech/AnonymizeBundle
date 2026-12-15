# Upgrade Guide

## Table of contents

- [Unreleased](#unreleased)
- [To 1.7.2](#to-172)
- [To 1.7.1](#to-171)
- [To 1.7.0](#to-170)
- [To 1.6.2](#to-162)
- [To 1.6.1](#to-161)
- [To 1.6.0](#to-160)
  - [Standard host](#standard-host)
  - [DDD host](#ddd-host)
  - [Removal in 2.0](#removal-in-20)
- [To 1.5.0](#to-150)
- [To 1.4.1](#to-141)
- [To 1.4.0](#to-140)
- [To 1.3.0](#to-130)
  - [Security changes that need action (SEC-004)](#security-changes-that-need-action-sec-004)
  - [Custom services (closed locator, REQ-DI-001)](#custom-services-closed-locator-req-di-001)
- [To 1.2.4](#to-124)
- [To 1.2.3](#to-123)
- [To 1.2.2](#to-122)
- [To 1.2.1](#to-121)
- [To 1.2.0](#to-120)
- [To 1.1.2](#to-112)
- [To 1.1.1](#to-111)
- [To 1.1.0](#to-110)
- [To 1.0.49](#to-1049)
- [General Upgrade Process](#general-upgrade-process)
- [Upgrade Instructions by Version](#upgrade-instructions-by-version)
  - [From 1.0.47 to 1.0.48](#from-1047-to-1048)
  - [From 1.0.46 to 1.0.47](#from-1046-to-1047)
  - [From 1.0.45 to 1.0.46](#from-1045-to-1046)
  - [Upgrading to 1.0.45](#upgrading-to-1045)
  - [Upgrading to 1.0.44](#upgrading-to-1044)
  - [Upgrading to 1.0.43](#upgrading-to-1043)
  - [Upgrading to 1.0.42](#upgrading-to-1042)
  - [Upgrading to 1.0.41](#upgrading-to-1041)
  - [Upgrading to 1.0.40](#upgrading-to-1040)
  - [Upgrading to 1.0.39](#upgrading-to-1039)
  - [Upgrading to 1.0.38](#upgrading-to-1038)
  - [Upgrading to 1.0.37](#upgrading-to-1037)
  - [Upgrading to 1.0.36](#upgrading-to-1036)
  - [Upgrading to 1.0.35](#upgrading-to-1035)
  - [Upgrading to 1.0.34](#upgrading-to-1034)
  - [Upgrading to 1.0.33](#upgrading-to-1033)
  - [Upgrading to 1.0.32](#upgrading-to-1032)
  - [Upgrading to 1.0.31](#upgrading-to-1031)
  - [Upgrading to 1.0.30](#upgrading-to-1030)
  - [Upgrading to 1.0.29](#upgrading-to-1029)
  - [Upgrading to 1.0.28](#upgrading-to-1028)
  - [Upgrading to 1.0.27](#upgrading-to-1027)
  - [Upgrading to 1.0.26](#upgrading-to-1026)
  - [Upgrading to 1.0.25](#upgrading-to-1025)
  - [Upgrading to 1.0.24](#upgrading-to-1024)
  - [Upgrading to 1.0.23](#upgrading-to-1023)
  - [Upgrading to 1.0.22](#upgrading-to-1022)
  - [Upgrading to 1.0.21](#upgrading-to-1021)
  - [Upgrading to 1.0.20](#upgrading-to-1020)
  - [Upgrading to 1.0.19](#upgrading-to-1019)
  - [Upgrading to 1.0.18](#upgrading-to-1018)
  - [Upgrading to 1.0.17](#upgrading-to-1017)
  - [Upgrading to 1.0.16](#upgrading-to-1016)
  - [Upgrading to 1.0.15](#upgrading-to-1015)
  - [Upgrading to 1.0.14](#upgrading-to-1014)
  - [Upgrading to 1.0.13](#upgrading-to-1013)
  - [Upgrading to 1.0.12](#upgrading-to-1012)
  - [Upgrading to 1.0.11](#upgrading-to-1011)
  - [Upgrading to 1.0.10](#upgrading-to-1010)
  - [Upgrading to 1.0.9](#upgrading-to-109)
  - [Upgrading to 1.0.8](#upgrading-to-108)
  - [Upgrading to 1.0.7](#upgrading-to-107)
  - [Upgrading to 1.0.6](#upgrading-to-106)
  - [Upgrading to 1.0.5](#upgrading-to-105)
  - [Upgrading to 1.0.4](#upgrading-to-104)
  - [Upgrading to 1.0.3](#upgrading-to-103)
  - [Upgrading to 1.0.2](#upgrading-to-102)
  - [Upgrading to 1.0.1](#upgrading-to-101)
  - [Upgrading to 1.0.0](#upgrading-to-100)
  - [Upgrading to 0.0.29](#upgrading-to-0029)
  - [Upgrading to 0.0.28](#upgrading-to-0028)
  - [Upgrading to 0.0.26](#upgrading-to-0026)
  - [Upgrading to 0.0.25](#upgrading-to-0025)
  - [Upgrading to 0.0.24](#upgrading-to-0024)
  - [Upgrading to 0.0.21](#upgrading-to-0021)
  - [Upgrading to 0.0.20](#upgrading-to-0020)
  - [Upgrading to 0.0.19](#upgrading-to-0019)
  - [Upgrading to 0.0.18](#upgrading-to-0018)
  - [Upgrading to 0.0.17](#upgrading-to-0017)
  - [Upgrading to 0.0.16](#upgrading-to-0016)
  - [Upgrading to 0.0.15](#upgrading-to-0015)
  - [Upgrading to 0.0.14](#upgrading-to-0014)
  - [Upgrading to 0.0.13](#upgrading-to-0013)
  - [Upgrading to 0.0.12](#upgrading-to-0012)
  - [Upgrading to 0.0.11](#upgrading-to-0011)
  - [Upgrading to 0.0.10](#upgrading-to-0010)
  - [Upgrading to 0.0.9](#upgrading-to-009)
  - [Upgrading to 0.0.8](#upgrading-to-008)
  - [Upgrading to 0.0.7](#upgrading-to-007)
  - [Upgrading to 0.0.6](#upgrading-to-006)
  - [Upgrading to 0.0.5](#upgrading-to-005)
  - [Upgrading to 0.0.4](#upgrading-to-004)
  - [Installing the bundle (first-time install)](#installing-the-bundle-first-time-install)
- [Troubleshooting Upgrades](#troubleshooting-upgrades)
  - [Common Issues](#common-issues)
  - [Getting Help](#getting-help)
- [Version Compatibility](#version-compatibility)
- [Additional Resources](#additional-resources)
- [Notes](#notes-17)

## Unreleased

## To 1.7.2

From **1.7.1**:

```bash
composer update nowo-tech/anonymize-bundle
```

## To 1.7.1

From **1.7.0**:

```bash
composer update nowo-tech/anonymize-bundle
```

## To 1.7.0

From **1.6.2**:

```bash
composer update nowo-tech/anonymize-bundle
```

Concurrency (REQ-RUNTIME-003), see [CONCURRENCY.md](CONCURRENCY.md):

- **New requirements:** `nowo-tech/transaction-doctrine ^1.6` and `nowo-tech/transaction-contract ^1.0`. The `doctrine/dbal` floor is now `^3.8.2 || ^4.0`: DBAL 2.13 and 3.0–3.8.1 are no longer supported. Nothing needs to be registered: the bundle uses the runner class directly, and adds no DBAL middleware and no listener.
- **BC (exception type):** a deadlock, lock wait timeout or serialization failure inside a chunk is now thrown from `AnonymizeService::anonymizeEntity()` as `Nowo\TransactionContract\TransientStorageFailure` (it extends `RuntimeException`). Before, the DBAL exception was thrown. The DBAL exception is now available from `getPrevious()`. Code that catches `Doctrine\DBAL\Exception\DeadlockException` or `LockWaitTimeoutException` around that call must catch `TransientStorageFailure` instead. Other exceptions are unchanged.
- **Row locks:** outside a dry run, a chunk locks its rows (`--batch-size`, default 100) until it commits, so application writes to those rows wait. Set a lock timeout on the connection (PostgreSQL waits forever by default). Lower `--batch-size` on busy tables.
- **Run while the application does not write.** Writes that land after a row's chunk committed are not anonymized again (see the residual risks in [CONCURRENCY.md](CONCURRENCY.md#residual-risks)).
- Row anonymizer services and `AnonymizePropertyEvent` listeners run while the chunk's rows are locked. Keep slow I/O (HTTP, mail, files) out of them.
- Composite primary keys are read in keyset chunks. The row order is the same, ordered by the key columns.

## To 1.6.2

Target **1.6.2**, from **1.6.1**: patch, no configuration change.

```bash
composer update nowo-tech/anonymize-bundle
```

- The faker cache is now cleared when the outermost console run starts and when it ends, even when another console
  listener throws or stops propagation; a nested run never clears the outer run's fakers.
  `AnonymizeConsoleBoundaryListener` (`@internal`) is not autoconfigured any more, now also listens to `console.error`,
  and its methods take the console event. New internal `Worker\UnitOfWorkFrames` (not a service).

## To 1.6.1

Target **1.6.1**, from **1.6.0**:

```bash
composer update nowo-tech/anonymize-bundle
```

Nothing to change: the same rows and columns are anonymized with the same values.

- A `shuffle` faker with a `seed` returns the same value as in 1.6.0 for the same seed and pool, but no longer
  reseeds PHP's global `mt_rand()`. If your own code relied on the global generator being reseeded at random after
  a seeded shuffle (unlikely), call `mt_srand()` yourself.
- The faker cache of `AnonymizeService` is now also cleared at the end of every outermost console command. If you run
  `AnonymizeService` from your own long-lived process outside console commands, call `reset()` between units of work
  (it is also tagged `kernel.reset`).

## To 1.6.0

Target **1.6.0**, from **1.5.x**:

```bash
composer update nowo-tech/anonymize-bundle
```

Nothing to change: the same rows and columns are anonymized, with the same guards (dry run, environment protection,
`--force`, transactions, batch size). Code on the deprecated API keeps working until 2.0 and reports deprecations.

### Standard host

- **Entity anonymizer services**: replace `EntityAnonymizerServiceInterface` with `RowAnonymizerInterface`.

  | 1.5 (deprecated) | 1.6 |
  | --- | --- |
  | `anonymize(EntityManagerInterface $em, ClassMetadata $metadata, array $record, bool $dryRun)` | `anonymizeRow(AnonymizeTarget $target, array $record, bool $dryRun)` |
  | `anonymizeBatch(EntityManagerInterface $em, ClassMetadata $metadata, array $records, bool $dryRun)` | `anonymizeRows(AnonymizeTarget $target, array $records, bool $dryRun)` |
  | `$metadata->getTableName()` / `getName()` / `getIdentifierColumnNames()` / `getColumnName($field)` | `$target->getTableName()` / `getEntityClass()` / `getIdentifierColumns()` / `getColumnName($field)` |
  | `$em->getConnection()` | inject your own `Connection` (do not open or commit transactions on the bundle's connection) |

  The method names differ, so one class may implement both interfaces during the migration; the bundle then calls
  `RowAnonymizerInterface`.
- **Event listeners**: replace the deprecated getters.

  | Deprecated (removed in 2.0) | Use |
  | --- | --- |
  | `BeforeAnonymizeEvent` / `AfterAnonymizeEvent::getEntityManager()` | `getEntityManagerName()`, or inject the connection |
  | `...EntityAnonymizeEvent::getMetadata()->getName()` / `getTableName()` | `getEntityClass()` / `getTableName()` / `getTarget()` |
  | `...EntityAnonymizeEvent::getReflection()` | `getEntityClass()` |
  | `AnonymizePropertyEvent::getProperty()->getName()` | `getPropertyName()` (`getFieldName()` for `embed.field`) |
  | `AnonymizePropertyEvent::getMetadata()` / `getEntityManager()` | `getTarget()` / `getTableName()` |
  | `new XxxEvent($em, $metadata, ...)` in tests | `XxxEvent::create(...)` |

  On an event built with `create()` the deprecated getters throw a `LogicException` (there is no entity manager).

### DDD host

Implement `RowAnonymizerInterface` and read the events through the scalar accessors: no Doctrine type is needed in
your infrastructure adapters (see USAGE, "Using it from a DDD / hexagonal application").

### Removal in 2.0

`EntityAnonymizerServiceInterface`, the Doctrine-typed event constructors and getters listed above. In 2.0 the event
constructors take the arguments of `create()`.

## To 1.5.0

Target **1.5.0**, from **1.4.x**:

```bash
composer update nowo-tech/anonymize-bundle
```

Nothing to change: `nowo_anonymize.entities` defaults to `{}`, so only attributes select what is anonymized, exactly
as in 1.4. The `anonymized` flag is still written only for `AnonymizableTrait` classes unless you configure
`mark_anonymized: true`.

- New optional parameters: `AnonymizeService::getAnonymizableProperties($reflection, $metadata = null)`,
  `AnonymizePropertyDiscovery::discover($reflection, $metadata = null, $configured = [])`, and a fifth constructor
  argument of `AnonymizeService` / second of `PreFlightCheckService` (the metadata provider). Code that builds these
  services by hand keeps working; pass the provider to use the configured selection.
- With the metadata passed (the commands do), an embedded value object mapped in XML is now followed, so
  `#[AnonymizeProperty]` on its fields is discovered. Before 1.5 such fields were silently ignored.
- **Pattern keys are now checked before any write.** A key in `includePatterns` / `excludePatterns` (attributes or
  configuration) that is not a column of the table, nor `association.field` of a joinable to-one relation, makes the
  pre-flight checks fail and the run stops. Such a pattern never matched anything: fix the key (use the column name,
  e.g. `customer_age`, not the property name `customerAge`). Embedded paths (`address.street`) are not pattern keys:
  use the column (`address_street`). Letter case does not matter (PostgreSQL returns `accountStatus` as
  `accountstatus`; both spellings work). On a JOINED inheritance child, use only the columns of the child's own
  table: inherited columns and the discriminator are in the parent table, which the run does not read.
- Anonymised camelCase columns (Doctrine default naming strategy) now pass pre-flight and are anonymised on
  PostgreSQL / Oracle. If you call `AnonymizeService::anonymizeEntity()` directly (without the pre-flight checks), a
  mapped anonymised column that is not in the table now throws a `RuntimeException` instead of being skipped.
- `nowo_anonymize.entities` keys must be written exactly as the class name (letter case included).
- Optional, for DDD / hexagonal hosts: select entities and fields under `nowo_anonymize.entities` instead of
  attributes (see USAGE, "Using it from a DDD / hexagonal application").

## To 1.4.1

From **1.4.0** — fix, no configuration change:

```bash
composer update nowo-tech/anonymize-bundle
```

- Listeners on `BeforeEntityAnonymizeEvent` now run, once per entity class, before its rows are read (they never ran
  before). An exception thrown by such a listener stops the run before that class is touched; classes processed
  before it stay anonymized (each chunk is committed), so fix the listener and run again.
- `anonymizeEntity()` now fails with a `RuntimeException` when a `BeforeEntityAnonymizeEvent` listener, an
  `AnonymizePropertyEvent` listener or an entity anonymizer service leaves a transaction open (or closes one it did not
  open). Before, the run reported the rows as updated while the writes stayed in the uncommitted outer transaction.
- No change to which rows or columns are anonymized.

## To 1.4.0

From **1.3.0**:

```bash
composer update nowo-tech/anonymize-bundle
```

## To 1.3.0

From **1.2.4**:

```bash
composer update nowo-tech/anonymize-bundle
```

### Security changes that need action (SEC-004)

- **`hash_preserve` key (outputs change).** `hash_preserve` is now an HMAC with a dedicated key instead of `sha256(value . salt)` with `%kernel.secret%`:
  1. Generate a key: `php -r 'echo bin2hex(random_bytes(32));'` and set `NOWO_ANONYMIZE_HASH_KEY=<value>` in `.env.local` (or your secret store) — or configure `nowo_anonymize.hash_preserve.key: '%env(MY_VAR)%'`. Without a key of at least 32 characters (placeholders such as `changeme` are rejected) every `hash_preserve` property fails.
  2. `algorithm: 'md5'` / `'sha1'` are rejected: use `sha256` (default) or `sha512`.
  3. `hash_preserve.default_salt` is deprecated and used as the key when `key` is not set; move the value to `key` (it must also be at least 32 characters).
  4. The per-attribute `salt` option is now a non-secret context (e.g. the column name), not the secret.
  5. Previously pseudonymised values **change**: re-run the anonymization on a fresh copy if you rely on matching hashes across runs. The output is pseudonymous, not anonymous — treat the key like a password.
- **`--stats-only` writes.** Scripts running `nowo:anonymize:run --stats-only` non-interactively must add `--force` (or `--dry-run` for a read-only report); TRUNCATE is confirmed or needs `--force`.
- **Terminal runs ask first.** Without `--force`, a run on a terminal asks `Anonymize these databases now?` (default no). Add `--force` to scripts that rely on a TTY.
- **`--interactive` without a terminal.** `nowo:anonymize:run --interactive -n` (or from cron / CI) is refused: use `--force` (or `--dry-run`).
- **Key quality.** Keys with fewer than 8 distinct characters, and demo / test keys containing `not-a-secret`, `demo-only` or `test-only` outside `APP_ENV=test`, are rejected; a run using `hash_preserve` stops at the pre-flight checks until the key is fixed (nothing is written).
- **File permissions.** Exports (`0700` directory, `0600` files), history and statistics files are owner-only; existing export / history / statistics directories created `0755` by earlier versions are switched to `0700` on the next run when the process owns them. If another user or process (CI artifact upload, web server) reads them, run it as the same user or copy the files explicitly. Anonymize **before** exporting.
- **Flex recipe.** The recipe no longer writes `APP_ENV=dev` into `.env`; set it yourself if you relied on it.
- **MongoDB script generator.** Only plain database / collection names are accepted; the generated script uses `db.getSiblingDB()` / `db.getCollection()`.
- **Custom export runners** keep working (`CommandRunnerInterface`); implement `ArgvCommandRunnerInterface` to receive argument vectors instead of shell strings.

### Custom services (closed locator, REQ-DI-001)

Behaviour changes for applications with custom services:

- **Custom fakers / entity anonymizers no longer need to be public.** The bundle resolves `#[AnonymizeProperty(type: 'service', service: ...)]` and `#[Anonymize(anonymizeService: ...)]` ids from a closed service locator instead of the service container. You can drop `public: true` from those services.
- **Duck-typed custom fakers** (a class with only a `generate()` method or `__invoke()`, without `Nowo\AnonymizeBundle\Faker\FakerInterface`) keep working when they are **public** (deprecated since 1.3: implement `FakerInterface`; they will not be resolved in 2.0). If such a service is private, tag it:

  ```yaml
  services:
      App\Anonymizer\LegacyReferenceGenerator:
          tags: ['nowo_anonymize.faker']
  ```

  Otherwise the run fails with `Service "<id>" not found. Custom faker services must implement ... or be tagged "nowo_anonymize.faker".` Implementing `FakerInterface` is the recommended fix.
- Arbitrary services that are neither fakers nor anonymizers can no longer be referenced from attributes (they were reachable through the full container before).
- `Nowo\AnonymizeBundle\Internal\KernelParameterBagAdapter` (`@internal`) was removed.
- `pattern_based` fallbacks now use the configured locale (they used a random locale before), and `--locale` keeps custom services available.

## To 1.2.4

From **1.2.3**:

```bash
composer update nowo-tech/anonymize-bundle
```

## To 1.2.3

From **1.2.2** — demo mongodb security update

```bash
composer update nowo-tech/anonymize-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.2.2

From **1.2.1** — FakerFactory autowiring aliases

```bash
composer update nowo-tech/anonymize-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.2.1

From **1.2.0** — security - mysqldump option-file password quoting fixed.

```bash
composer update nowo-tech/anonymize-bundle
```

- No application upgrade steps. Passwords containing quotes and `#` are now passed correctly to mysqldump.

## To 1.2.0

From **1.1.2** — security - dump passwords off argv, export config enforced, Symfony >=6.4.

```bash
composer update nowo-tech/anonymize-bundle
```

- `nowo:anonymize:export-db` now fails unless `nowo_anonymize.export.enabled: true` is set; without `--connection` it exports only `export.connections` when that list is non-empty.
- Database passwords are passed via temporary 0600 credential files (no longer on the command line); dumps no longer contain mysqldump stderr.
- Symfony 6.0–6.3 are no longer supported. Exporting MongoDB via `MONGODB_URL` needs mongodump ≥ 100.3.0.

## To 1.1.2

From **1.1.1** — dependency refresh and repository maintenance.

```bash
composer update nowo-tech/anonymize-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.1.1

From **1.1.0** — dependency refresh and PHPStan 2.3.1 fixes.

```bash
composer update nowo-tech/anonymize-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.1.0

From **1.0.49** — non-interactive anonymization CLI gate.

```bash
composer update nowo-tech/anonymize-bundle
php bin/console cache:clear
```

- Non-interactive runs that would write (no `--dry-run`) now require `--force` or `--interactive`. Update cron/CI scripts accordingly.

## To 1.0.49

From **1.0.48** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/anonymize-bundle
php bin/console cache:clear
```

- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

This guide provides step-by-step instructions for upgrading the Anonymize Bundle between versions.

## General Upgrade Process

1. **Backup your database**: Always backup your database before running anonymization
2. **Check the changelog**: Review [CHANGELOG.md](CHANGELOG.md) for breaking changes in the target version
3. **Update composer**: Run `composer update nowo-tech/anonymize-bundle`
4. **Update configuration**: Apply any configuration changes required for the new version
5. **Clear cache**: Run `php bin/console cache:clear`
6. **Test your application**: Verify that anonymization functionality works as expected

## Upgrade Instructions by Version

### From 1.0.47 to 1.0.48

**Release Date**: 2026-09-25

#### What's New

- **Doctrine embeddables**: place `#[AnonymizeProperty]` on fields inside `#[ORM\Embeddable]` classes. The host entity still needs `#[Anonymize]` and `#[ORM\Embedded]`. Nested fields are anonymized using Doctrine paths (`phoneNumber.number` → column with embed `columnPrefix`).
- See [USAGE.md](USAGE.md#doctrine-embeds-ormembedded).

#### Breaking Changes

None for typical attribute usage. If you call `AnonymizeService::getAnonymizableProperties()` directly, each item now includes `fieldName` (use it instead of `$property->getName()` when resolving columns for embeds).

#### Migration Steps

1. Update and clear cache:
   ```bash
   composer update nowo-tech/anonymize-bundle
   php bin/console cache:clear
   ```
2. (Optional) Move embed PII anonymization from custom subscribers/SQL onto `#[AnonymizeProperty]` on the embeddable fields.

### From 1.0.46 to 1.0.47

**Release Date**: 2026-09-24

#### What's New

- **FrankenPHP / long-lived processes**: close worker-audit findings W-01–W-03 (locale overrides no longer mutate shared faker generators; `HashFaker` drops Faker `unique()`; `AnonymizeStatistics` implements `ResetInterface`).
- **Docs**: `docs/FRANKENPHP-WORKER-AUDIT.md`.

#### Breaking Changes

None for typical CLI consumers. Behavioural notes if you call fakers from a shared container:

- Locale/`country` overrides on Address/Country/Language fakers no longer permanently change the service’s default locale (correct for workers; same as constructor locale for later calls).
- `HashFaker` output entropy no longer depends on Faker’s unique map (still random via `text` + `randomNumber`).

#### Migration Steps

1. Update and clear cache:
   ```bash
   composer update nowo-tech/anonymize-bundle
   php bin/console cache:clear
   ```

No configuration changes required. See [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md).

### From 1.0.45 to 1.0.46

**Release Date**: 2026-08-24

#### What's New

- **Demos:** MySQL env policy in FrankenPHP stack (REQ-DEMO-011).
- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).

#### Breaking Changes

None.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

### Upgrading to 1.0.45

**Release Date**: 2026-08-19

#### What's New

- **CI:** `composer audit --locked` after dependency install (REQ-SEC / P3). No application upgrade steps.

#### Breaking Changes

None.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

### Upgrading to 1.0.44

**Release Date**: 2026-08-18

#### What's New

- No application upgrade steps. **Demos only:** Hot Reload Bundle `^1.4` (FrankenPHP Mercure/`hot_reload`, `dev`/`test`).

#### Breaking Changes

None for application consumers of `nowo-tech/anonymize-bundle`.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

### Upgrading to 1.0.43

**Release Date**: 2026-08-18

#### What's New

- **Demo only**: FrankenPHP Symfony 8 demo enables **Nowo Hot Reload** (with Twig Inspector) in `dev`/`test`. Not part of the published bundle API.
- **Docs**: README/roadmap aligned with shipped functionality (#16).
- **Dev tooling**: rector 2.6.2, phpstan-frankenphp 1.1.0.

#### Breaking Changes

None for application consumers of `nowo-tech/anonymize-bundle`.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

No application or configuration changes are required. If you run the demo: `composer update` in `demo/symfony8` and keep Hot Reload out of production.

### Upgrading to 1.0.42

**Release Date**: 2026-08-10

#### What's New

- **Security (#13)**:
  - DSN denylist also matches Doctrine connection params (`url` / `host` / `dbname`).
  - `--stats-json` / `--stats-csv` cannot write outside `stats_output_dir`.
  - `hash_preserve.default_salt` (default `null` → `%kernel.secret%`) when faker `salt` is empty.
- **CI**: stale action bump; sync-releases workflow hardened against ARG_MAX.

#### Breaking Changes / behavioural notes

- **`hash_preserve` without an explicit `salt`**: outputs change because hashing now uses `%kernel.secret%` (or your configured `hash_preserve.default_salt`) instead of an empty salt. Set `hash_preserve.default_salt: ''` only if you intentionally need the previous unsalted behaviour (not recommended).
- **Stats flags**: absolute or `../` paths outside `stats_output_dir` now fail; write under the configured directory (or adjust `stats_output_dir`).
- **Environment protection**: local Doctrine hosts/DB names containing denylist markers (e.g. `prod`) will be blocked even if env URLs are clean — tune `blocked_dsn_substrings` if needed.

#### Migration Steps

1. Update and clear cache:
   ```bash
   composer update nowo-tech/anonymize-bundle
   php bin/console cache:clear
   ```
2. If you rely on stable `hash_preserve` values across environments, set an explicit salt in faker options or configure:
   ```yaml
   nowo_anonymize:
       hash_preserve:
           default_salt: 'your-stable-dev-salt'
   ```
3. Point `--stats-json` / `--stats-csv` at paths under `stats_output_dir`.

See [SECURITY.md](SECURITY.md) and [CONFIGURATION.md](CONFIGURATION.md#hash_preserve).

### Upgrading to 1.0.41

**Release Date**: 2026-08-01

#### What's New

- **Maintenance**: demo Symfony 8 lockfile / config reference refresh (Symfony 8.1.2); root tooling lock bumps (php-cs-fixer, rector). No runtime API changes.

#### Breaking Changes

None.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

No application or configuration changes are required.

### Upgrading to 1.0.40

**Release Date**: 2026-08-01

#### What's New

- **Maintenance**: lockfile refreshes (bundle + demo) and README TOC link for Tests and coverage. No runtime API changes.

#### Breaking Changes

None.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

No application or configuration changes are required.

### Upgrading to 1.0.39

**Release Date**: 2026-07-29

#### What's New

- **Demo**: `CustomReferenceFaker` updated for `FakerOptions|array` (see [Upgrading to 1.0.35](#upgrading-to-1035) if you maintain a similar custom faker).

#### Breaking Changes

None for application consumers of the published package. Demo-only signature fix.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

If you copied the demo `CustomReferenceFaker`, widen `generate()` to `FakerOptions|array` and normalize with `FakerOptions::normalize($options)`.

### Upgrading to 1.0.38

**Release Date**: 2026-07-29

#### What's New

- **Maintainer tooling (REQ-MAKE-010)**: root and aggregate `demo/` Makefiles use Compose V2 (`docker compose`) with V1 fallback, consistent with `demo/symfony8`.

#### Breaking Changes

None.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

No application or configuration changes are required.

### Upgrading to 1.0.37

**Release Date**: 2026-07-29

#### What's New

- **CI / demo tooling**: `demo/symfony8` prefers `docker compose` (V2) over the legacy `docker-compose` binary so `make demo-smoke` works on GitHub Actions.

#### Breaking Changes

None.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

No application or configuration changes are required.

### Upgrading to 1.0.36

**Release Date**: 2026-07-29

#### What's New

- **Maintainer tooling (REQ-MAKE-009)**: Makefiles optionally include monorepo `.scripts` helpers (`-include`) so CI / standalone clones do not error when those files are missing.

#### Breaking Changes

None.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

No application or configuration changes are required.

### Upgrading to 1.0.35

**Release Date**: 2026-07-28

#### What's New

- **REQ-PHP-001 — Typed `FakerOptions` DTO**: `FakerInterface::generate()` accepts `FakerOptions|array`.
  - New class `Nowo\AnonymizeBundle\Faker\FakerOptions` (immutable value object).
  - Call sites that pass plain arrays continue to work (union type + `FakerOptions::normalize()`).
  - Prefer `FakerOptions::fromArray([...])` for new code.
- **REQ-DI-001**: console commands use explicit constructor dependencies (no `ContainerInterface` grab-bag); `AnonymizationHistoryService` uses `psr/clock` `ClockInterface`.
- **REQ-TEST-011**: `make demo-smoke` + scheduled/tag workflow `.github/workflows/demo-smoke.yml`.
- **REQ-CS-006 / REQ-PHP-001**: PHPStan `ignoreErrors: []` at level 8; `AnonymizeBundle` is `final`.
- **REQ-REL-003**: `check-open-prs` passes `--repo` resolved from `origin` when needed.

#### Breaking Changes

- **Custom fakers** implementing `FakerInterface` **must** widen `generate()` to `FakerOptions|array` (PHP will not accept an `array`-only signature against the updated interface).
- **Manual command construction** (rare): command constructors no longer take `ContainerInterface`; wire the explicit services (Symfony autoconfigure continues to work).
- **`AnonymizeBundle` is `final`**: do not extend the bundle class.

#### Migration Steps

1. Update and clear cache:
   ```bash
   composer update nowo-tech/anonymize-bundle
   php bin/console cache:clear
   ```
2. Update custom faker signatures:

```php
// Before:
public function generate(array $options = []): mixed

// After:
use Nowo\AnonymizeBundle\Faker\FakerOptions;

public function generate(FakerOptions|array $options = []): mixed
{
    $opts = FakerOptions::normalize($options)->all();
    // use $opts['key'] as before …
}
```

Optional call-site preference (arrays still valid):

```php
$faker->generate(FakerOptions::fromArray(['min' => 18, 'max' => 65]));
```

### Upgrading to 1.0.34

**Release Date**: 2026-07-27

#### What's New

- **Maintainer tooling (REQ-REL-003 / REQ-MAKE-002)**: `make check-open-prs` (`.scripts/check-open-prs.sh`) fails on unresolved open GitHub PRs; wired into `release-check` after `check-no-cursor-coauthor`.

#### Breaking Changes

None for application consumers.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

No application or configuration changes are required. Maintainers: resolve open PRs (or label `hold` / `do-not-merge` with a future `review-by: YYYY-MM-DD` in the PR body) before `make release-check` / tagging.

### Upgrading to 1.0.33

**Release Date**: 2026-07-27

#### What's New

- **Security (REQ-SEC-004)**: all `nowo:anonymize:*` commands share `EnvironmentProtectionService` (env + config file checks + DSN/host denylist via `environment_protection.blocked_dsn_substrings`).
- **Truncate safety**: `nowo:anonymize:run` requires interactive confirmation or `--force` before TRUNCATE; non-interactive runs without `--force` abort truncate.
- **REQ-SF-005**: PHPUnit / CI use `SYMFONY_DEPRECATIONS_HELPER=max[direct]=0`.
- **REQ-SF-003 / REQ-DI-001**: commands inject `EnvironmentProtectionService` and `ManagerRegistry`; redundant `console.command` YAML tags removed (`#[AsCommand]` only).
- **Coverage / docs**: PHP Lines **100%**; README and GitHub About aligned (REQ-TEST-003 / REQ-TEST-007 / REQ-DOCS-018).

#### Breaking Changes

- Command constructors now require `EnvironmentProtectionService` (and `ManagerRegistry` where Doctrine is used). Manual `new Command($container)` call sites must be updated (Symfony DI / autoconfigure continues to wire this automatically).
- Non-interactive truncate without `--force` no longer proceeds silently.

#### Migration Steps

1. Update the bundle and clear cache:
   ```bash
   composer update nowo-tech/anonymize-bundle
   php bin/console cache:clear
   ```
2. CI/scripts that truncate tables: add `--force` when appropriate.
3. Optionally tune `nowo_anonymize.environment_protection.blocked_dsn_substrings` if legitimate local DSNs contain blocked markers (see [CONFIGURATION.md](CONFIGURATION.md#environment_protection)).

### Upgrading to 1.0.32

**Release Date**: 2026-07-23

#### What's New

- **CI**: restores test assertions so PHPUnit no longer reports risky tests (`failOnRisky=true`).

#### Breaking Changes

None.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

No application or configuration changes are required.

### Upgrading to 1.0.31

**Release Date**: 2026-07-23

#### What's New

- **Maintainers**: PHPStan `treatPhpDocTypesAsCertain: true` with an empty baseline; test-only ignores for redundant type assertions.
- **Correctness**: polymorphic truncate path uses Doctrine’s `INHERITANCE_TYPE_NONE` constant; tests aligned with real Doctrine inheritance constants.
- **Internal hardening**: tighter PHPDocs/types (`NullFaker` return type `null`, services/commands/helpers annotations).
- **Docs**: FrankenPHP banner as transparent PNG.

#### Breaking Changes

None.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

No application or configuration changes are required.

### Upgrading to 1.0.30

**Release Date**: 2026-07-23

#### What's New

- **Docs**: README highlights FrankenPHP worker mode friendliness (badge image under `docs/images/`).
- **Maintainers**: PHPStan ignore for the intentional `proc_open` coverage hook in tests.

#### Breaking Changes

None.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

No application or configuration changes are required.

### Upgrading to 1.0.29

**Release Date**: 2026-07-22

#### What's New

- **Demos**: removed `demo/symfony7`; `demo/symfony8` remains. Bundle compatibility with Symfony 7.x is unchanged.
- **PHPStan (maintainers)**: optional FrankenPHP rules via `nowo-tech/phpstan-frankenphp`.
- **Export**: `MONGODB_URL` resolved via `$_SERVER` / `getenv()` for FrankenPHP worker compatibility.

#### Breaking Changes

None for Composer integrators. If you relied on the **Symfony 7 demo** in this repository, use `demo/symfony8` instead.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **(Optional)** If you cloned repository demos, use `demo/symfony8`; `demo/symfony7` no longer exists.

### Upgrading to 1.0.28

**Release Date**: 2026-07-22

#### What's New

- **REQ-RUNTIME-001**: `export.timeout` (default **180** seconds) for dump/compression subprocesses via Symfony Process; demo Caddy/PHP deadlines documented.
- **Dependency**: `symfony/process` (`^6 || ^7 || ^8`) is now a direct `require` (usually already present in Symfony apps).
- **Standards compliance**: coverage ≥99%, `down-dev`, pre-commit hook, FrankenPHP `FRANKENPHP_MODE` / PHP 8.5 on Symfony 8 demo.

#### Breaking Changes

None. New optional config key with a safe default; Composer will install `symfony/process` if missing.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **(Optional)** Tune export timeout if dumps need longer than 180s:
   ```yaml
   nowo_anonymize:
       export:
           enabled: true
           timeout: 300
   ```
   Keep PHP `max_execution_time` and Caddy write timeout **above** this value (see [DEMO-FRANKENPHP.md](DEMO-FRANKENPHP.md#timeouts-req-runtime-001)).

### Upgrading to 1.0.27

**Release Date**: 2026-07-16

#### What's New

- **REQ-GIT-001 tooling**: `check-no-cursor-coauthor` ignores local `git replace`; strip script requires a clean working tree.
- **Code quality**: selected classes marked `readonly` via Rector (no API or runtime change for integrators).
- **Documentation**: `docs/GITLAB_CI.md` replaced by [`docs/GITHUB_CI.md`](GITHUB_CI.md) (GitHub Actions `git-hygiene`).
- **Demos**: `update-deps` Make include wired with `COMPOSE` / `SERVICE_PHP` for Symfony 7 and 8 demos.

#### Breaking Changes

None. No API, configuration, or runtime requirement changes for Composer integrators.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **(Contributors only)** If you linked to `docs/GITLAB_CI.md`, use [`docs/GITHUB_CI.md`](GITHUB_CI.md) instead.

### Upgrading to 1.0.26

**Release Date**: 2026-07-15

#### What's New

- **Documentation**: all `docs/` files are English-only (FR-DOCS-001); coverage notes moved to `docs/TEST_COVERAGE_PROPOSAL.md`.
- **Spec Kit baseline**: updated requirements (EmailFaker uniqueness, REQ-GIT-001, coverage exclusions, PHP 8.2+).
- **`check-no-cursor-coauthor.sh`**: stricter repository-root validation for CI and monorepo checkouts.

#### Breaking Changes

None. No API, configuration, or runtime requirement changes for Composer integrators.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **(Contributors only)** If you linked to `PROPUESTA-TESTS-COBERTURA.md`, use `docs/TEST_COVERAGE_PROPOSAL.md` instead.

### Upgrading to 1.0.25

**Release Date**: 2026-07-15

#### What's New

- **REQ-GIT-001**: `strip-cursor-coauthor-from-history` script to clean Cursor trailers from already-pushed commits (`make strip-cursor-coauthor-from-history`).
- **`check-no-cursor-coauthor.sh`**: shows commits with co-author when validation fails.
- **CI docs**: REQ-GIT-001 requirements (job `git-hygiene`, full history checkout). See [`GITHUB_CI.md`](GITHUB_CI.md) (formerly `GITLAB_CI.md`).

#### Breaking Changes

None. No API or runtime requirement changes for Composer integrators.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **(Contributors only)** If CI fails due to co-author in remote history:
   ```bash
   make strip-cursor-coauthor-from-history
   make check-no-cursor-coauthor
   git push --force-with-lease origin main
   ```
   See [GITHUB_CI.md](GITHUB_CI.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

### Upgrading to 1.0.24

**Release Date**: 2026-07-15

#### What's New

- **`CODE_OF_CONDUCT.md`**: community standards (Contributor Covenant v2.1).
- **REQ-GIT-001**: the repository rejects `Co-authored-by: Cursor` / `cursoragent@cursor.com` trailers in history (CI + `make check-no-cursor-coauthor`). Contributors who clone the repo must run `make setup-hooks` once.
- **`phpunit.xml.dist`**: coverage exclusions for CLI/service orchestration classes (`AnonymizeCommand`, `AnonymizeService`, `OrmHelper`).

#### Breaking Changes

None. No API, configuration, or runtime requirements change for Composer package consumers.

#### Migration Steps

1. **Update the bundle** (if you use Composer):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **(Repository contributors only)** Install hooks and verify history before committing:
   ```bash
   make setup-hooks
   make check-no-cursor-coauthor
   ```

### Upgrading to 1.0.23

**Release Date**: 2026-07-14

#### What's New

- **`EmailFaker`**: by default appends a unique suffix to the email local-part (e.g. `user.123@domain.test`) using the row `id` field, avoiding `UNIQUE` constraint errors on tables with unique email.
- **`AnonymizeService`**: all fakers receive the row record (merged with values already anonymized in the same pass).
- **`DatabaseExportService`**: fix for `unlink()` warning after gzip/bzip2 compressed export.
- **PHP 8.2+**: minimum PHP requirement raised from 8.1 to 8.2.
- **Demos**: removed `demo/symfony6`; `demo/symfony7` and `demo/symfony8` remain. Bundle compatibility with Symfony 6.1+ is unchanged.
- **Maintenance**: CodeRabbit workflow, Spec Kit baseline, and associated documentation (no impact on integrators who only use the package via Composer).

#### Breaking Changes

- **PHP 8.2+ required**: PHP 8.1 is no longer supported. Upgrade your runtime before updating the bundle:
  ```bash
  php -v   # must be >= 8.2
  composer update nowo-tech/anonymize-bundle
  ```

**Behavior change (no API break):** emails generated with the `email` faker include a unique suffix when a row record is available (`ensure_unique` defaults to `true`). If you need the previous format without a suffix:

```php
#[AnonymizeProperty(type: 'email', options: ['ensure_unique' => false])]
private ?string $email = null;
```

#### Migration Steps

1. **Upgrade PHP** to 8.2 or higher if you still use 8.1.

2. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

3. **(Optional)** If you cloned repository demos, use `demo/symfony7` or `demo/symfony8`; `demo/symfony6` no longer exists.

4. **(Optional)** If tests or fixtures assume emails without an id suffix, adjust expectations or disable `ensure_unique` on the entity.

5. **(Optional)** Local QA:
   ```bash
   make test
   ```

### Upgrading to 1.0.22

**Release Date**: 2026-06-13

#### What's New

- **PHPStan**: level 8 static analysis with baseline; typing improvements in `src/` and tests (no public API changes).
- **Demos**: removed `demo/symfony6` from the repository; Symfony 7 and 8 demos remain. Bundle compatibility with Symfony 6.1+ is unchanged.

#### Breaking Changes

None for bundle consumers. If you relied on the **Symfony 6 demo** in this repository, use `demo/symfony7` or `demo/symfony8` instead.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **(Optional)** If you cloned demos, use `demo/symfony7` or `demo/symfony8`; remove local references to `demo/symfony6`.

3. **(Optional)** Local QA:
   ```bash
   make test
   composer phpstan
   ```

### Upgrading to 1.0.21

**Release Date**: 2026-06-11

#### What's New

- **Demos**: duplicate Twig Inspector registration removed from `bundles.php`; Symfony 7+ routes and reference aligned. No public bundle API changes.

#### Breaking Changes

None.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **(Optional)** If you maintain a demo fork, remove duplicate `TwigInspectorBundle` entries from `config/bundles.php` if present.

### Upgrading to 1.0.20

**Release Date**: 2026-06-10

#### What's New

- **Doctrine discriminators**: `OrmHelper` resolves discriminator column names without ArrayAccess; `AnonymizeService` and demos aligned.
- **CI / Symfony**: tests on Symfony 7.4 and 8.1 in addition to 6.4, 7.0, and 8.0.
- **Maintenance**: `make update-deps` updates bundle and demo locks; [SPEC-DRIVEN-DEVELOPMENT.md](SPEC-DRIVEN-DEVELOPMENT.md) for contributors.

#### Breaking Changes

None.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **(Optional)** If you maintain demos or forks using `$fieldMapping['columnName']` or `$discCol['name']`, use `OrmHelper` / `ClassMetadata::getColumnName()`.

3. **(Optional)** Local QA:
   ```bash
   make test
   ```

### Upgrading to 1.0.19

**Release Date**: 2026-06-10

#### What's New

- **Doctrine compatibility**: the bundle no longer uses deprecated `FieldMapping` ArrayAccess and `getName()` on DBAL schema objects / connections. Logic is centralized in `OrmHelper` and `DbalHelper` with fallback for DBAL 2–4 and ORM 2.13–3.x.
- **No public API changes**: exposed commands, services, and attributes are unchanged.

#### Breaking Changes

None. Transparent upgrade for projects using the bundle as a Composer dependency.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **(Optional)** If you maintain a fork or extension that accessed `$metadata->getFieldMapping(...)['columnName']` or `$column->getName()`, migrate to `OrmHelper::getFieldColumnName()` / `OrmHelper::getColumnNameFromFieldMapping()` and `DbalHelper::getSchemaObjectName()`.

3. **(Optional)** Local QA:
   ```bash
   make test
   ```

### Upgrading to 1.0.18

**Release Date**: 2026-05-07

#### What's New

- **Pattern matching**: patterns with `|` and `%` in include/exclude filters: split by `|` first, then each part may use LIKE wildcards. Review rules that mixed both if they depended on the previous order.
- **SQLite**: improved driver detection when Doctrine reports the SQLite platform with different capitalization.
- **Repository**: GitHub templates, CODEOWNERS, and security policies under `.github/`; helper scripts under `.scripts/`.
- **Demos**: startup URL messages and optional Compose DNS for WSL/Docker environments with Packagist resolution issues.

#### Breaking Changes

None for bundle consumers at the PHP API level. Behaviour change only for **pattern strings** that combine `|` and `%` (see [CHANGELOG](CHANGELOG.md) for 1.0.18).

#### Composer constraints

`composer.json` allows `symfony/*` **^6.0**. You still need **Symfony ≥ 6.1** in practice because the bundle uses `#[Autowire]` (see [README](../README.md#requirements)). Do not install on Symfony 6.0 alone.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **(Optional)** If you use patterns with `|` and `%`, validate in staging that filters still match expected records.

3. **(Optional)** Local QA:
   ```bash
   make test-coverage
   ```

### Upgrading to 1.0.17

**Release Date**: 2026-03-25

#### What's New

- **JsonFaker**: preserves float precision in JSON generated from schemas (using `JSON_PRESERVE_ZERO_FRACTION`) so `json_decode()` returns `float` consistently on PHP 8.5+.
- **GenerateMongoAnonymizedFieldCommand**: document scan now skips unreadable PHP files (`is_readable()`), avoiding "Permission denied" warnings and improving test/runtime determinism.
- **Testing**: history test robustness adjustments to avoid flakiness from second-boundary changes in fast environments/CI.

#### Breaking Changes

None. No public bundle API changes.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **(Optional)** Run local QA:
   ```bash
   make test-coverage
   ```

### Upgrading to 1.0.16

**Release Date**: 2026-03-24

#### What's New

- **Docker networking**: In this repository, the **root** `docker-compose.yml` and **demo** stacks no longer map MySQL/PostgreSQL to host ports. Containers use service hostnames (`mysql`, `postgres`) on the Compose network. If you relied on `localhost:3306x` / `5432x` from the host, use **phpMyAdmin** / **pgAdmin** in the demos, or `docker compose exec php …`, or add optional `ports` in a local `docker-compose.override.yml` (not committed).
- **Tests and CI**: Integration tests and `DbalHelperTest` were adjusted for Symfony Console wrapping and DBAL 4 mock constraints; no change to bundle public APIs.
- **Demos**: `composer.lock` files include **`nowo-tech/twig-inspector-bundle`** so `make up` / `composer install` work out of the box.

#### Breaking Changes

**None** for the bundle as a Composer dependency (`nowo-tech/anonymize-bundle`). Changes above affect **this repo’s** Docker layouts and demo projects only.

#### Migration Steps

1. **Update the bundle** (consumers):
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clone / demo users**: Pull latest `composer.lock` under `demo/symfony8` or run `composer update nowo-tech/twig-inspector-bundle` inside the demo if you maintain a fork.

3. **Optional**: Recreate demo containers after pulling (`make down && make up` in each demo) so Compose picks up the new port layout.

### Upgrading to 1.0.15

**Release Date**: 2026-03-16

#### What's New

- **Command runner abstraction**: The bundle introduces `CommandRunnerInterface` and `SystemCommandRunner` so `DatabaseExportService` and related commands can be tested deterministically. All database export commands (`nowo:anonymize:export-db` and internal services) now use this abstraction to execute shell commands.
- **Statistics display service**: The statistics rendering and export logic used by `nowo:anonymize:run` has been extracted to `AnonymizeStatisticsDisplay`, improving test coverage and making it easier to evolve reporting without touching the main command flow.
- **Documentation and testing**: Documentation for configuration, commands, testing and demos has been significantly expanded. The internal test suite has been reorganized into `Unit/` and `Integration/` layers with much higher coverage (especially for exports, pattern matching, and environment protection).

#### Breaking Changes

None. There are no public API or configuration changes; all refactors are internal to the bundle.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **(Optional) Run your application tests** to benefit from the improved safety net:
   ```bash
   php bin/phpunit
   # or your project-specific test command
   ```

3. No configuration or code changes are required. If you instantiate `DatabaseExportService` manually (uncommon), the constructor signature remains compatible; the new `CommandRunnerInterface` parameter is optional and defaults to `SystemCommandRunner`.

### Upgrading to 1.0.14

**Release Date**: 2026-02-22

#### What's New

- **Pre-release checks**: The main project Makefile has a `release-check` target that runs code style, tests with coverage, and demo healthchecks. Useful before creating a new tag. The demo Makefile (`symfony8`) has `release-verify`, `restart`, and `build` targets for local and CI use.

#### What's Changed

- **Code style**: PHP CS Fixer fixes only; no API or behaviour change for the bundle.

#### Breaking Changes

None. Fully backward compatible.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache** (optional):
   ```bash
   php bin/console cache:clear
   ```

3. No configuration or code changes required.

### Upgrading to 1.0.13

**Release Date**: 2026-02-21

#### What's Fixed

- **Custom anonymizer service (anonymizeService)**: The bundle resolves custom anonymizer services by service id (typically the class FQCN). In Symfony, services are private by default and are inlined when the container is compiled, so `$container->get(YourAnonymizer::class)` can fail with "The service or alias has been removed or inlined". If you use `#[Anonymize(anonymizeService: YourAnonymizer::class)]` (or any service id), **declare that service as public** in your `config/services.yaml` so the bundle can resolve it. See the demo: `App\Service\SmsNotificationAnonymizerService` is set to `public: true` in `demo/symfony8`.

#### Demo-only changes

- **Docker / make install**: The demo Makefile (`symfony8`) uses `docker-compose run --rm php composer install` for the install step so `make install` and `make up` work even when the PHP container has exited (e.g. because `vendor/` was missing). No action needed unless you maintain a fork of the demo.
- **PostgreSQL init**: The demo's Postgres init script was updated so the `users` table uses columns `first_name`, `last_name`, `credit_card` (matching Doctrine's underscore naming). If you already ran the demo and have a Postgres data directory (e.g. `demo/symfony8/.data/postgres`), remove it and run `make setup` again so the init runs with the new schema; otherwise the `postgres` entity manager will fail pre-flight with "Column first_name (from mapping) does not exist".

#### Breaking Changes

None. If you already use a custom anonymizer service and it is not public, you may see "service has been removed or inlined" when running `nowo:anonymize:run`; making the service public fixes it.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **If you use `anonymizeService`** (custom anonymizer by class name or service id): Ensure that service is public in your app. For example in `config/services.yaml`:
   ```yaml
   services:
       App\Service\YourAnonymizerService:
           public: true
   ```

3. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

4. No other configuration or code changes required.

### Upgrading to 1.0.12

**Release Date**: 2026-02-16

#### What's New

- **Chunked processing**: Anonymization now loads records in chunks of `batch_size` (config or `--batch-size`) instead of loading the full table into memory. Each chunk is committed in a single transaction, reducing the number of commits and keeping memory bounded.
- **Custom anonymizer: record or batch**: Services implementing `EntityAnonymizerServiceInterface` can choose to work record-by-record (existing behaviour) or by batch. Implement `supportsBatch(): bool` and `anonymizeBatch(..., array $records, ...): array`; when `supportsBatch()` returns `true`, the bundle calls `anonymizeBatch()` once per chunk.

#### Breaking Changes

- **EntityAnonymizerServiceInterface**: The interface now has three methods. Any class that implements it must implement:
  - **`supportsBatch(): bool`** — Return `false` for record-by-record (bundle calls `anonymize()` per record), or `true` for batch (bundle calls `anonymizeBatch()` per chunk).
  - **`anonymize(...): array`** — Unchanged; single record, returns column => value.
  - **`anonymizeBatch(EntityManagerInterface $em, ClassMetadata $metadata, array $records, bool $dryRun): array`** — Returns a map `int $index => array<string, mixed>` (updates for each record in the chunk). Only called when `supportsBatch()` is `true`.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Implement the new interface methods** in every class that implements `EntityAnonymizerServiceInterface`:
   - Add `public function supportsBatch(): bool` — return `false` to keep current record-by-record behaviour, or `true` to use batch mode.
   - Add `public function anonymizeBatch(EntityManagerInterface $em, ClassMetadata $metadata, array $records, bool $dryRun): array` — if you use record-by-record, you can implement it by calling `anonymize()` for each record and returning `[$index => $updates, ...]` for non-empty updates. See the demo `SmsNotificationAnonymizerService` in `demo/symfony8/src/Service/` for an example.

3. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

4. No configuration changes required. Existing `batch_size` (or `--batch-size`) now controls both chunk size for reading and one transaction per chunk for writes.

### Upgrading to 1.0.11

**Release Date**: 2026-02-17

#### What's Fixed

- **UtmFaker**: When using `min_length`/`max_length` with types campaign, term, or content, the generated value now always respects those limits after the output format is applied (e.g. snake_case, lowercase). No configuration change needed.
- **CI**: Test suite compatibility with PHP 8.4/8.5 and different Symfony Console versions (no functional change for the bundle).

#### Breaking Changes

None. Fully backward compatible.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. No configuration or code changes required.

### Upgrading to 1.0.10

**Release Date**: 2026-02-17

#### What's Changed

- **Entities with only `anonymizeService`**: If an entity has `#[Anonymize(anonymizeService: 'your_service_id')]` and **no** `#[AnonymizeProperty]` on any field, the command now processes it and calls your service for each record. Previously the entity was skipped with "No properties found". No configuration change needed; existing entities that already had at least one `AnonymizeProperty` are unchanged.

#### Breaking Changes

None. Fully backward compatible.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. No configuration or code changes required. Entities that use only a custom anonymize service (no property attributes) will now be processed automatically.

### Upgrading to 1.0.9

**Release Date**: 2026-02-16

#### What's Fixed

- **FakerFactory autowiring**: The bundle now injects `FakerFactory` explicitly into `AnonymizeService` and `PreFlightCheckService`, so you no longer get "Cannot autowire ... FakerFactory excluded" when the app or bundle excludes that type from autowiring.
- **Synthetic kernel**: Commands and services no longer depend on the `kernel` service, avoiding "kernel is synthetic" errors in environments like FrankenPHP. Paths use the `kernel.project_dir` parameter when available.
- **`--entity` option**: The short form `-e` was removed to avoid conflict with Symfony's global `--env` (`-e`). Use `--entity` only (e.g. `--entity "App\Entity\User"`).

#### Breaking Changes

None. Fully backward compatible. If you used the short form `-e` for `--entity` in scripts, switch to `--entity`.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. No configuration changes required. If you had scripts using `-e` for the entity filter, change them to `--entity`.

### Upgrading to 1.0.8

**Release Date**: 2026-02-17

#### What's New

- **`--entity` on `nowo:anonymize:run`**: You can limit anonymization to one or more entity class names (e.g. `--entity "App\Entity\SmsNotification"`). Useful to test a single entity, its `anonymizeService` or event listeners.
- **FakerFactory in app services**: If you inject `Nowo\AnonymizeBundle\Faker\FakerFactory` in your own services, register those services only in dev/test (e.g. in `config/services/dev/services.yaml`) so the container can resolve the dependency. The bundle also exposes the alias `nowo_anonymize.faker_factory` for explicit wiring. See CONFIGURATION.md → "Using FakerFactory in your own services".

#### Breaking Changes

None. Fully backward compatible.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. No configuration or code changes required. Optional: use `--entity` to run anonymization for specific entities; move any app services that depend on `FakerFactory` to dev/test-only registration if you see "no such service exists".

### Upgrading to 1.0.7

**Release Date**: 2026-02-16

#### What's Fixed

- **Doctrine DBAL 4 / CI**: Identifier quoting now uses the database platform when available, ensuring compatibility with DBAL 4 (e.g. PHP 8.1 CI) where connection-level quoting may not be mockable. No configuration or code changes required for application code.

#### Breaking Changes

None. Fully backward compatible.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. No configuration or code changes required.

### Upgrading to 1.0.6

**Release Date**: 2026-02-17

#### What's Fixed

- **PostgreSQL**: When using `AnonymizableTrait`, the `anonymized` column is now updated with SQL literals `TRUE`/`FALSE` on PostgreSQL instead of integers `1`/`0`, resolving `SQLSTATE[42804]: Datatype mismatch` for boolean columns. No configuration or code changes required.

#### Breaking Changes

None. Fully backward compatible.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. No configuration or code changes required. If you use PostgreSQL and had been hitting the boolean column error, anonymization will now succeed.

### Upgrading to 1.0.5

**Release Date**: 2026-02-16

#### What's New

- **Anonymization via custom service (`anonymizeService`)**: You can delegate the anonymization of an entity to a service (e.g. for polymorphic subtypes or custom logic).
  - Add `anonymizeService: 'your_service_id'` to `#[Anonymize]`.
  - The service must implement `Nowo\AnonymizeBundle\Service\EntityAnonymizerServiceInterface` and implement `anonymize($em, $metadata, $record, $dryRun)` returning `[ column => value ]` for columns to update.
  - When `anonymizeService` is set, `AnonymizeProperty` attributes on that entity are ignored; the service is responsible for all updates. See demos: `SmsNotification` + `SmsNotificationAnonymizerService`.

- **Truncate by discriminator (polymorphic entities)**: For entities using Doctrine Single Table Inheritance (STI) or Class Table Inheritance (CTI), when `truncate: true` the bundle now deletes only the rows belonging to that entity's discriminator value instead of truncating the whole table.
  - No configuration change: the bundle detects inheritance from metadata and uses `DELETE FROM table WHERE discriminator_column = value` for polymorphic entities, and full truncate for normal entities.
  - When anonymizing, only records matching the entity's discriminator are loaded and updated.

#### Breaking Changes

None. Fully backward compatible.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Optional**: Use `anonymizeService` for entities that need custom anonymization logic; implement `EntityAnonymizerServiceInterface` and register your service. See [USAGE.md](USAGE.md) and demo entities `SmsNotification` / `SmsNotificationAnonymizerService`.

4. **Optional**: If you use STI/CTI entities with `truncate: true`, no change needed; truncation will now only remove rows for that subtype.

#### What's Fixed

- **Doctrine ORM 3**: Discriminator metadata is read correctly when using Doctrine ORM 3.x (`DiscriminatorColumnMapping`). No action required.
- **UtmFaker**: Campaign generation now respects `min_length`/`max_length` in all cases.

#### Demo fixes (if you run the demos)

- **Notification list/detail pages**: Breadcrumb and notification templates were updated so the list route is always `notification_index` (never `notification_index_index`). No action needed unless you copied demo templates; in that case use `listRoute: 'notification_index'` and `routePrefix: 'notification'` when including `_breadcrumbs.html.twig` for notification pages, and ensure `_breadcrumbs.html.twig` uses the shared `_route` logic (see demo `templates/_breadcrumbs.html.twig`).

### Upgrading to 1.0.4

**Release Date**: 2026-02-04

#### What's New

- **Map Faker**: New faker type for value substitution (if value is X, put Y).
  - Options: `map` (required), `default` (optional). See [FAKERS.md](FAKERS.md).
  - Example: `#[AnonymizeProperty(type: FakerType::MAP, options: ['map' => ['active' => 'status_a', 'inactive' => 'status_b'], 'default' => 'status_unknown'])]`

- **Demos: AnonymizePropertySubscriber**: Example listener for `AnonymizePropertyEvent` (e.g. pre-process files before anonymizing a field), declared with `#[AsEventListener]` (Symfony 6.3+).

#### What's Fixed

- **UtmFaker**: `generateTerm()` now respects `min_length` and `max_length`; previously a single short word could produce a string shorter than `min_length`.

#### Breaking Changes

None. Fully backward compatible.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Optional**: Use the new map faker for status/role-style fields; see demos `FakerTypeExample` (status field) and [FAKERS.md](FAKERS.md).

### Upgrading to 1.0.3

**Release Date**: 2026-02-04

#### What's New

This release extends **excludePatterns** and **includePatterns** with two backward-compatible options:

1. **Array value (OR for one field)**  
   You can use an array of values for a single field instead of `|` in a string.  
   Example: `'email' => ['%@nowo.tech', 'user@example.com']` (equivalent to `'email' => '%@nowo.tech|user@example.com'`).

2. **Multiple configs (OR between configs)**  
   You can pass a list of pattern sets; the record is excluded (or included) when **any** set matches.  
   Example: `excludePatterns: [ ['role' => 'admin'], ['status' => 'deleted'] ]` — exclude when role=admin **or** status=deleted.

#### Breaking Changes

None. Existing single-config and string values (including `|`) continue to work as before.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Optional: adopt new syntax**
   - Use array value for one field: `'field' => ['value1', 'value2']` instead of `'field' => 'value1|value2'`.
   - Use multiple configs: `excludePatterns: [ ['role' => 'admin'], ['status' => 'deleted'] ]` for OR between conditions.

See [CONFIGURATION.md](CONFIGURATION.md#multiple-configs-or-between-sets) and [USAGE.md](USAGE.md) for examples.

### Upgrading to 1.0.2

**Release Date**: 2026-01-27

#### What's New

This release adds support for **table truncation** (emptying tables before anonymization) with configurable execution order.

#### New Features

1. **Table Truncation**: You can now configure entities to have their tables emptied before anonymization using the `truncate` option in `#[Anonymize]`.

2. **Truncation Ordering**: Use `truncate_order` to control the order in which tables are truncated, important for handling foreign key dependencies.

#### Migration Steps

No breaking changes. The new options are optional and default to `false` and `null` respectively.

**Example Usage**:

```php
// Before (no truncation)
#[Anonymize]
class TempData
{
    // ...
}

// After (with truncation)
#[Anonymize(truncate: true, truncate_order: 1)]
class TempData
{
    // ...
}
```

**Key Points**:
- Truncation is executed **BEFORE** anonymization, regardless of entity processing order
- Tables with explicit `truncate_order` are truncated first (lower numbers = earlier)
- Tables without `truncate_order` are truncated alphabetically after explicit orders
- Foreign key constraints are handled automatically (MySQL, PostgreSQL, SQLite)

**Demo Fixtures**:
- `TempDataFixtures`: 8 records of temporary data (emails, names, phones)
- `CacheDataFixtures`: 6 records of cache data with complex JSON values
- `LogEntryFixtures`: 10 records of log entries with messages, IPs, and dates

These fixtures are available in all demo projects (Symfony 6, 7, and 8) and can be loaded using:
```bash
php bin/console doctrine:fixtures:load
```

See [USAGE.md](USAGE.md#truncating-tables-emptying-before-anonymization) for detailed documentation and examples.

### Upgrading to 1.0.1

**Release Date**: 2026-01-27

#### What's New

- **UTM Faker**: New faker type for anonymizing UTM (Urchin Tracking Module) parameters
  - Supports all UTM parameter types: `source`, `medium`, `campaign`, `term`, and `content`
  - Multiple format options: `snake_case`, `kebab-case`, `camelCase`, `lowercase`, `PascalCase`
  - Custom lists support for sources, mediums, and campaigns
  - Prefix and suffix options
  - Configurable min/max length for campaign, term, and content
  - Perfect for anonymizing marketing campaign tracking data
  - Example: `#[AnonymizeProperty(type: FakerType::UTM, options: ['type' => 'source', 'format' => 'snake_case'])]`

- **Example Custom Faker**: Reference implementation for creating custom faker services
  - Located at `src/Faker/Example/ExampleCustomFaker.php`
  - Comprehensive example showing best practices
  - Demonstrates preserving original values, accessing record fields, and using EntityManager
  - Can be copied and adapted for your project
  - Perfect reference for creating custom fakers

- **New Demo Entities**: 
  - `CustomFakerExample`: Demonstrates `ExampleCustomFaker` usage
  - `MarketingCampaign`: Demonstrates `UtmFaker` usage with all parameter types

#### Breaking Changes

None - This is a backward-compatible feature release.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Review new features** (optional):
   - Check `ExampleCustomFaker` at `src/Faker/Example/ExampleCustomFaker.php` for custom faker reference
   - Review `CustomFakerExample` and `MarketingCampaign` entities in demo projects
   - See `USAGE.md` for comprehensive examples of UTM faker and custom fakers

4. **Test your application**:
   - Verify that existing anonymization functionality works as expected
   - If you want to use UTM faker, review the `MarketingCampaign` demo for examples
   - If you want to create custom fakers, use `ExampleCustomFaker` as a reference

#### Migration Notes

This release adds two new features:

1. **UTM Faker**: Use `FakerType::UTM` or `'utm'` as the faker type with `type` option:
   ```php
   #[AnonymizeProperty(
       type: FakerType::UTM,
       options: ['type' => 'source', 'format' => 'snake_case']
   )]
   ```

2. **Example Custom Faker**: Copy `src/Faker/Example/ExampleCustomFaker.php` to your project and adapt it:
   ```php
   // Copy to your project (e.g., src/Service/YourCustomFaker.php)
   // Change namespace to match your project
   // Implement your custom logic
   ```

### Upgrading to 1.0.0

**Release Date**: 2026-01-24

#### What's New

- **Demo: ProtectedUser Entity**: Comprehensive example demonstrating entity-level `excludePatterns`
  - Shows how to exclude entire records from anonymization using multiple exclusion patterns
  - Demonstrates email pattern matching, role-based exclusion, ID ranges, and status-based exclusion
  - Includes 25+ fixture records covering all scenarios
  - Perfect reference for understanding how to protect specific records from anonymization

- **Documentation**: Enhanced documentation for entity-level pattern filtering
  - Clarified how `excludePatterns` work at entity level
  - Added comprehensive examples and use cases

#### Breaking Changes

None - This is a backward-compatible release. The bundle is now considered stable and production-ready for development environments.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Review new demo** (optional):
   - Check `ProtectedUser` entity in demo projects for comprehensive `excludePatterns` examples
   - Review `ProtectedUserFixtures` for detailed exclusion pattern scenarios

4. **Test your application**:
   - Verify that existing anonymization functionality works as expected
   - If you want to use entity-level `excludePatterns`, review the `ProtectedUser` demo for examples

#### Migration Notes

This release marks the **1.0.0 milestone**, indicating that the bundle is stable and feature-complete for development use. All core functionality is well-tested and documented.

If you're using entity-level `excludePatterns`, the `ProtectedUser` demo provides comprehensive examples of:
- Excluding records by email patterns (e.g., `'%@visitor.com'`)
- Excluding records by role (e.g., `'admin'`)
- Excluding records by ID ranges (e.g., `'<=100'`)
- Excluding records by status with OR operator (e.g., `'archived|deleted'`)
- Multiple exclusion patterns working together

### Upgrading to 0.0.29

**Release Date**: 2026-01-24

#### What's New

- **Pattern-Based Faker**: Construct values from other fields while preserving patterns
  - New faker type: `pattern_based`
  - Perfect for fields derived from other fields (e.g., username from email with number suffix)
  - Extracts patterns from original values and appends them to anonymized source field values
  - Options: `source_field` (required), `pattern` (regex), `pattern_replacement`, `separator`, `fallback_faker`, `fallback_options`
  - Example: `#[AnonymizeProperty(type: 'pattern_based', options: ['source_field' => 'email', 'pattern' => '/(\\(\\d+\\))$/'])]`
  - Automatically receives the full record with already anonymized values
  - See [EXAMPLES_PATTERN_BASED.md](EXAMPLES_PATTERN_BASED.md) for detailed examples

- **Copy Faker**: Copy values from other fields
  - New faker type: `copy`
  - Perfect for fields that should be identical after anonymization (e.g., email and emailCanonical)
  - Simply copies the anonymized value from the source field
  - Options: `source_field` (required), `fallback_faker`, `fallback_options`
  - Example: `#[AnonymizeProperty(type: 'copy', options: ['source_field' => 'email'])]`
  - Automatically receives the full record with already anonymized values

- **Demo: UserAccount Entity**: New example entity demonstrating `copy` and `pattern_based` fakers
  - Shows complete workflow: email → username (with pattern) → usernameCanonical (same) → emailCanonical (copy)
  - Available in all demo projects (Symfony 6, 7, 8)

#### Breaking Changes

None - This is a backward-compatible feature release.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Review new fakers** (optional):
   - Check [EXAMPLES_PATTERN_BASED.md](EXAMPLES_PATTERN_BASED.md) for usage examples
   - Review [USAGE.md](USAGE.md) for complete documentation
   - See [FAKERS.md](FAKERS.md) for faker descriptions

4. **Test your application**:
   - Verify that existing anonymization functionality works as expected
   - If you want to use the new fakers, update your entity attributes accordingly

#### Migration Example

If you have fields that are derived from other fields and want to preserve patterns:

**Before** (using separate fakers):
```php
#[AnonymizeProperty(type: 'email', weight: 1)]
public string $email;

#[AnonymizeProperty(type: 'username', weight: 2)]
public string $username;  // Loses pattern from original
```

**After** (using pattern_based):
```php
#[AnonymizeProperty(type: 'email', weight: 1)]
public string $email;

#[AnonymizeProperty(
    type: 'pattern_based',
    weight: 2,
    options: [
        'source_field' => 'email',
        'pattern' => '/(\\(\\d+\\))$/',  // Preserves (15) pattern
        'pattern_replacement' => '$1',
    ]
)]
public string $username;  // Preserves pattern: email@domain.com(15)
```

If you have fields that should be identical:

**Before** (using same faker type):
```php
#[AnonymizeProperty(type: 'email', weight: 1)]
public string $email;

#[AnonymizeProperty(type: 'email', weight: 2)]
public string $emailCanonical;  // May generate different value
```

**After** (using copy):
```php
#[AnonymizeProperty(type: 'email', weight: 1)]
public string $email;

#[AnonymizeProperty(
    type: 'copy',
    weight: 2,
    options: [
        'source_field' => 'email',
    ]
)]
public string $emailCanonical;  // Always same as email
```

### Upgrading to 0.0.28

**Release Date**: 2026-01-23

#### What's New

- **Nullable Option for All Fakers**: Generate `null` values with configurable probability
  - New options: `nullable` (bool) and `null_probability` (0-100)
  - Works with all faker types
  - Useful for simulating optional fields and creating more realistic anonymized datasets
  - Example: `['nullable' => true, 'null_probability' => 30]` generates null 30% of the time
  - When a value is determined to be null, it bypasses faker generation and sets the field to `null` directly
  - Preserves null values during type conversion to prevent null from being converted to empty strings

- **Preserve Null Option for All Fakers**: Skip anonymization when original value is null
  - New option: `preserve_null` (bool)
  - Works with all faker types
  - If `preserve_null` is `true` and the original value is `null`, the field is skipped (not anonymized)
  - If `preserve_null` is `true` and the original value has a value, it is anonymized normally
  - Useful for anonymizing only fields that have values, leaving nulls unchanged
  - Example: `['preserve_null' => true]` - only anonymizes if the field has a value
  - Takes precedence over `nullable` option when original value is null

- **Demo: Contact Entity**: New example entity demonstrating `nullable` and `preserve_null` options
  - Shows how to use both options together with different faker types
  - Includes comprehensive fixtures with 8 records covering all use cases
  - Available in all demo projects (Symfony 6, 7, 8)

#### Breaking Changes

None - This is a backward-compatible feature release.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Optional: Use new options** in your entities:
   ```php
   // Generate null values with 20% probability
   #[AnonymizeProperty(
       type: 'email',
       options: ['nullable' => true, 'null_probability' => 20]
   )]
   private ?string $optionalEmail = null;

   // Only anonymize if field has a value (preserve nulls)
   #[AnonymizeProperty(
       type: 'dni_cif',
       options: ['type' => 'dni', 'preserve_null' => true]
   )]
   private ?string $legalId = null;
   ```

#### Notes

- No configuration changes required
- New options are optional and work with all existing faker types
- Existing anonymization configurations continue to work unchanged
- Both options can be used together for maximum flexibility
- See [USAGE.md](USAGE.md) for detailed examples and use cases

### Upgrading to 0.0.26

**Release Date**: 2026-01-21

#### What's Fixed

- **AnonymizeService**: Fixed boolean and null value handling in SQL UPDATE queries
  - Boolean `false` values were incorrectly converted to empty string `''` instead of `'0'`
  - Boolean `true` values now correctly converted to `'1'`
  - `null` values now correctly converted to SQL `NULL` (unquoted)
  - Resolves `SQLSTATE[HY000]: General error: 1366 Incorrect integer value: '' for column 'is_active'` error
  - Affects MySQL `tinyint` columns and other boolean-type columns

#### What's Changed

- **Demo Projects**: Enhanced Symfony 6 demo Makefile
  - Added `update-symfony` command to help migrate from Symfony 6.0 to 6.1+
  - Updated help text to reflect Symfony 6.1+ requirement
  - Improved documentation for bundle installation process

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **No configuration changes required**: This is a bug fix release

#### Notes

- This release fixes a critical bug affecting boolean and null value handling in SQL queries
- If you encountered errors with boolean columns (especially `tinyint` in MySQL), this release resolves them
- All functionality remains unchanged, only bug fixes

### Upgrading to 0.0.25

**Release Date**: 2026-01-21

#### What's Fixed

- **Services Configuration**: Fixed FakerFactory autowiring error
  - Resolved "Cannot autowire service AnonymizeService: argument FakerFactory has been excluded" error
  - `FakerFactory` is now explicitly registered in services configuration
  - No functional changes, only fixes a configuration issue

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **No configuration changes required**: This is a bug fix release

#### Notes

- This release fixes a critical bug in v0.0.24
- If you encountered the FakerFactory autowiring error, this release resolves it
- All functionality remains unchanged

### Upgrading to 0.0.24

**Release Date**: 2026-01-21

#### What's Changed

- **Services Configuration**: Simplified `services.yaml` configuration
  - Now uses autowiring pattern for fakers (cleaner and more maintainable)
  - Reduced configuration complexity while maintaining full functionality
  - All fakers continue to work exactly as before

- **Documentation**: Complete documentation update
  - All documentation now consistently states Symfony 6.1+ requirement
  - Added requirement notes to all major documentation files
  - Updated demo projects documentation

#### What's Fixed

- **Demo Projects**: Fixed Symfony version inconsistencies
  - All demo dependencies now correctly use Symfony 6.1+
  - Updated demo documentation to reflect correct requirements

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **No configuration changes required**: This release focuses on code cleanup and documentation improvements

#### Notes

- This release is fully backward compatible
- All existing functionality remains unchanged
- Services configuration is now cleaner but works identically
- If you're using Symfony 6.0, you must upgrade to 6.1+ first (see v0.0.23 upgrade guide)

### Upgrading to 0.0.21

**Release Date**: 2026-01-21

#### What's New

- **DbalHelper Enhancement**: New `getDriverName()` method
  - Provides cross-version compatibility for getting database driver names
  - Supports DBAL 2.x and 3.x with multiple fallback strategies
  - Used internally by export commands for better compatibility

- **Demo UI Improvements**: Enhanced navigation and visual consistency
  - Breadcrumbs navigation added to all CRUD pages
  - Standardized anonymized badge display with icons
  - Reusable template components for consistency

- **MongoDB Fixtures**: Improved fixture loading
  - Enhanced fixture scripts with better error handling
  - New reload script for manual fixture management
  - All MongoDB collections now have sample data

#### What's Fixed

- **HashPreserveFaker**: Fixed "requires a 'value' option" error
  - `AnonymizeService` now automatically passes the original value
  - No manual configuration needed for `hash_preserve` faker type
  - Resolves errors when anonymizing entities with hash preservation

- **ExportDatabaseCommand**: Fixed DBAL compatibility error
  - Resolved "Call to undefined method Driver::getName()" error
  - Improved compatibility across different Doctrine DBAL versions
  - Works correctly in Symfony 6.1+, 7.0, and 8.0

#### What's Changed

- **AnonymizeService**: Enhanced faker option handling
  - Automatically injects original value for `hash_preserve` faker
  - Maintains full backward compatibility
  - Improves developer experience

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **No configuration changes required**: This release focuses on bug fixes and improvements

#### Notes

- This release is fully backward compatible
- All existing functionality remains unchanged
- HashPreserveFaker now works automatically without manual value configuration
- Export commands now work correctly across all DBAL versions

### Upgrading to 0.0.20

**Release Date**: 2026-01-20

#### What's New

- **DbalHelper**: New static helper class for DBAL operations
  - `DbalHelper::quoteIdentifier()` can be used from anywhere
  - No instantiation required, fully static methods
  - Centralized DBAL compatibility handling

- **AbstractCommand**: New base class for commands
  - All commands now extend from `AbstractCommand`
  - Provides common functionality and helper methods
  - Maintains backward compatibility

- **Testing Infrastructure**: New testing tools
  - Automated testing script: `scripts/test-commands.sh`
  - Comprehensive testing guide: `docs/TESTING_COMMANDS.md`

#### What's Changed

- **Code Refactoring**: Improved code organization
  - `quoteIdentifier()` logic moved to `DbalHelper` static class
  - Commands use `self::SUCCESS/FAILURE` instead of `Command::SUCCESS/FAILURE`
  - Better code reusability and maintainability

#### What's Fixed

- **PreFlightCheckService**: Fixed method call error
  - Resolved "Call to undefined method getEntityManager()" error
  - Improved database column existence checking

- **DBAL Compatibility**: Enhanced compatibility
  - Better support for different DBAL versions
  - Automatic fallback for older DBAL versions

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **No configuration changes required**: This is a refactoring and bugfix release

#### Notes

- This release is fully backward compatible
- All existing functionality remains unchanged
- Code improvements are internal and transparent to users
- New `DbalHelper` class can be used in custom code if needed

### Upgrading to 0.0.19

**Release Date**: 2026-01-20

#### What's New

- **Demo Improvements**: Enhanced demo applications with better navigation and user experience
  - Added "Back to List" links in all form pages for better navigation
  - Added missing links in home page for EmailSubscription, SystemLog, and all MongoDB collections
  - Added SQLite connection links in sidebar navigation for all ORM entities
  - Improved consistency across all three demo applications (Symfony 6, 7, and 8)

#### What's Fixed

- **Demo Navigation**: Fixed missing `connection` parameter in home page links
  - EmailSubscription and SystemLog links now correctly include the `connection` parameter
  - Resolved routing error: "Some mandatory parameters are missing ("connection") to generate a URL"

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **No configuration changes required**: This release only includes demo improvements and fixes

#### Notes

- This release is fully backward compatible
- All changes are in demo applications only, no bundle code changes
- No action required for production applications

### Upgrading to 0.0.18

**Release Date**: 2026-01-20

#### What's Fixed

- **Symfony 6.1+ Compatibility**: All commands now fully compatible with Symfony 6.1+, 7.0, and 8.0
  - Command help text moved from `#[AsCommand]` attribute to `setHelp()` method
  - No breaking changes, only internal improvements for compatibility

- **DatabaseExportService**: Fixed autowiring configuration issue
  - Service now correctly configured with all required parameters
  - No action required, fix is automatic

- **Test Improvements**: Fixed flaky tests and PHP warnings
  - Improved test robustness for Faker randomness
  - Fixed overflow warnings in UsernameFaker

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **No configuration changes required**: This is a bugfix release with no breaking changes

#### Notes

- This release is fully backward compatible
- All existing functionality remains unchanged
- Improved compatibility with Symfony 6.1+

### Upgrading to 0.0.17

**Release Date**: 2026-01-20

#### What's New

- **Enhanced Reporting**: Improved statistics and export capabilities
  - New `--stats-csv` option to export statistics to CSV format
  - Success rate calculation and display (global and per-entity)
  - Enhanced statistics tables with success rate column
  - Configurable output directory for statistics via `stats_output_dir` configuration
  - Relative file paths in `--stats-json` and `--stats-csv` automatically use configured output directory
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

- **Anonymization History**: Track and manage anonymization runs
  - New `nowo:anonymize:history` command to view and manage anonymization history
  - Automatic saving of anonymization run metadata after each execution
  - List all anonymization runs with filtering options (limit, connection)
  - View detailed information about specific runs
  - Compare two anonymization runs side-by-side
  - Cleanup old runs to manage storage
  - History stored in JSON format with index file for quick access
  - Configurable history directory via `history_dir` configuration option

- **Configuration Enhancements**:
  - New `stats_output_dir` configuration option (default: `%kernel.project_dir%/var/stats`)
  - New `history_dir` configuration option (default: `%kernel.project_dir%/var/anonymize_history`)
  - New `export` configuration section for database export settings
  - All command help text moved to `#[AsCommand]` attributes

#### Breaking Changes

None - This is a backward-compatible feature release.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Optional: Update configuration** (if you want to customize statistics, history, or export settings):
   ```yaml
   # config/packages/dev/nowo_anonymize.yaml
   nowo_anonymize:
       # Directory for statistics exports (JSON/CSV)
       stats_output_dir: '%kernel.project_dir%/var/stats'
       
       # Directory for anonymization history
       history_dir: '%kernel.project_dir%/var/anonymize_history'
       
       # Database export configuration
       export:
           enabled: false  # Set to true to enable
           output_dir: '%kernel.project_dir%/var/exports'
           filename_pattern: '{connection}_{database}_{date}_{time}.{format}'
           compression: gzip
           connections: []
           auto_gitignore: true
   ```

4. **Optional: Use new features**:
   ```bash
   # Export statistics to CSV
   php bin/console nowo:anonymize:run --stats-csv stats.csv
   
   # View anonymization history
   php bin/console nowo:anonymize:history
   
   # View details of a specific run
   php bin/console nowo:anonymize:history --run-id abc123def456
   
   # Compare two runs
   php bin/console nowo:anonymize:history --compare abc123,def456
   
   # Export databases
   php bin/console nowo:anonymize:export-db
   
   # Export with custom settings
   php bin/console nowo:anonymize:export-db --compression zip --output-dir /tmp/exports
   ```

#### Migration Notes

- The new configuration options are optional - defaults work out of the box
- If you don't specify `stats_output_dir`, statistics will be saved in `var/stats/` by default
- If you don't specify `history_dir`, history will be saved in `var/anonymize_history/` by default
- Anonymization history is automatically saved after each run - no action required
- Database export is disabled by default (`export.enabled: false`) - enable it in config if needed
- No database schema changes required
- Existing anonymization functionality remains unchanged

---

### Upgrading to 0.0.16

**Release Date**: 2026-01-20

#### What's New

- **Relationship Patterns Support**: You can now use patterns that reference related entities
  - Use dot notation to access related entity fields (e.g., `'type.name'`, `'customer.status'`)
  - The bundle automatically builds SQL JOINs to access related entity data
  - Works with all pattern operators: comparison, SQL LIKE, and OR operator
  - Example: `#[Anonymize(includePatterns: ['type.name' => '%HR', 'status' => 'completed'])]`
  - Only anonymizes records where the related entity's field matches the pattern

- **Demo Enhancements**: New Type entity example demonstrating relationship patterns
  - Type entity with relationship to Order
  - Comprehensive fixtures showing relationship pattern usage
  - MongoDB CRUD now visible in navigation menu

#### Breaking Changes

None - This is a backward-compatible feature release.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Optional: Use relationship patterns** (if you have related entities):
   ```php
   #[Anonymize(includePatterns: ['type.name' => '%HR'])]
   class Order
   {
       #[ORM\ManyToOne]
       private ?Type $type = null;
   }
   ```

#### Migration Notes

- Relationship patterns are optional - existing patterns continue to work
- No database schema changes required
- No configuration changes required
- Relationship patterns require that the association exists in Doctrine metadata

---

### Upgrading to 0.0.15

**Release Date**: 2026-01-20

#### What's New

- **MongoDB Field Migration Command**: New command `nowo:anonymize:generate-mongo-field` to generate JavaScript scripts for adding `anonymized` field to MongoDB documents
  - Supports automatic detection of MongoDB document classes with `--scan-documents`
  - Supports manual collection specification with `--collection` option
  - Generates mongosh-compatible scripts
  - Complements the existing SQL migration command

- **Demo Enhancements**: Improved CRUD navigation in all demo projects
  - All entity CRUDs now accessible from home page
  - Better organization of links by entity type
  - Enhanced MongoDB fixture scripts

#### Breaking Changes

None - This is a backward-compatible feature release.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Optional: Generate MongoDB scripts** (if using MongoDB):
   ```bash
   php bin/console nowo:anonymize:generate-mongo-field --scan-documents
   ```

#### Migration Notes

- The new MongoDB command is optional and only needed if you're preparing MongoDB documents for future anonymization
- No database schema changes required
- No configuration changes required

---

### Upgrading to 0.0.14

**Release Date**: 2026-01-20

#### What's New

- **Pattern Matching Enhancement**: PatternMatcher now supports multiple values with `|` (OR) operator
  - You can now use patterns like `'status' => 'inactive|unsubscribed'` to match multiple values
  - Supports SQL LIKE patterns with `%` wildcard: `'email' => '%@test-domain.com|%@example.com'`
  - Useful for complex pattern matching scenarios

- **Entity-Level Pattern Filtering Fix**: Entity-level patterns are now correctly applied
  - Patterns from `#[Anonymize]` attribute are now applied before processing records
  - Ensures correct filtering based on entity-level `includePatterns`/`excludePatterns`

- **Demo Enhancements**: New `EmailSubscription` entity with comprehensive pattern examples
  - Demonstrates domain-based email anonymization
  - Shows conditional anonymization based on status
  - Includes ~50 fixture records covering all pattern combinations

#### Breaking Changes

None - This is a backward-compatible bug fix and feature release.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Verify installation**:
   ```bash
   php bin/console list nowo:anonymize
   ```

4. **Update your entities** (optional):
   - You can now use the `|` (OR) operator in patterns for multiple value matching
   - Example: `includePatterns: ['status' => 'inactive|unsubscribed']`
   - Example: `includePatterns: ['email' => '%@test-domain.com|%@example.com']`

#### Notes

- No configuration changes required
- Entity-level patterns now work correctly (if you were experiencing issues with filtering)
- New pattern matching features are backward compatible
- Existing anonymization configurations continue to work unchanged

### Upgrading to 0.0.13

**Release Date**: 2026-01-19

#### What's New

- **Enhanced Existing Fakers**: Improved IbanFaker, AgeFaker, NameFaker, and SurnameFaker
- **New Fakers**: Added 3 new faker types (HashPreserveFaker, ShuffleFaker, ConstantFaker)
- **Pre-flight Checks**: Comprehensive validation before anonymization execution
- **Progress Bars**: Visual progress indicators for anonymization process
- **Enhanced Environment Protection**: Improved safety checks
- **Debug and Verbose Modes**: Enhanced output options
- **Info Command**: New command to display anonymizer information
- **Event System**: Symfony events for extensibility
- **Demo Coverage**: Complete faker examples in all demos (100% coverage)

#### Breaking Changes

None - This is a backward-compatible feature release.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Verify installation**:
   ```bash
   php bin/console list nowo:anonymize
   ```

#### Notes

- No configuration changes required
- New features are automatically available after update
- Existing anonymization configurations continue to work unchanged

### Upgrading to 0.0.12

**Release Date**: 2026-01-19

#### What's New

- **New Fakers**: Added 9 new faker types (Phase 1 continued implementation)
  - `password`: Generate anonymized passwords with length, special chars, numbers, and uppercase options
  - `ip_address`: Generate anonymized IP addresses (IPv4/IPv6) with version and type (public/private/localhost) options
  - `mac_address`: Generate anonymized MAC addresses with separator and uppercase options
  - `uuid`: Generate anonymized UUIDs (v1/v4) with version and format options
  - `hash`: Generate anonymized hash values (MD5, SHA1, SHA256, SHA512) with algorithm and length options
  - `coordinate`: Generate anonymized GPS coordinates with format, precision, and bounds options
  - `color`: Generate anonymized color values (hex, rgb, rgba) with format and alpha options
  - `boolean`: Generate anonymized boolean values with true_probability option
  - `numeric`: Generate anonymized numeric values (int/float) with type, min, max, and precision options
  - All new fakers registered in `FakerType` enum and `FakerFactory`
  - Total fakers available: 23 (8 original + 15 new)

- **Testing Improvements**:
  - Comprehensive test coverage: 216 tests, 512 assertions
  - Code coverage: 45.80% line coverage (414/904 lines), 52.78% class coverage (19/36 classes)
  - All fakers have dedicated test suites

- **Service Registration Fix**:
  - Fixed `MaskingFaker` service registration issue
  - Explicit service definition added to `services.yaml`

#### Breaking Changes

None - This is a backward-compatible feature release.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Verify installation**:
   ```bash
   php bin/console list nowo:anonymize
   ```

4. **Update your entities** (optional):
   - You can now use the new faker types in your `#[AnonymizeProperty]` attributes
   - See [README.md](../README.md) for examples of each faker type

#### Notes

- No configuration changes required
- New fakers are automatically available after update
- Existing anonymization configurations continue to work unchanged
- You can start using new faker types immediately in your entities
- See [ROADMAP.md](ROADMAP.md) for planned future fakers

### Upgrading to 0.0.11

**Release Date**: TBD

#### What's New

- **New Fakers**: Added 6 new faker types (Phase 1 implementation)
  - `address`: Generate anonymized street addresses with country, format, and postal code options
  - `date`: Generate anonymized dates with min/max date, format, and type (past/future/between) options
  - `username`: Generate anonymized usernames with length, prefix, suffix, and number options
  - `url`: Generate anonymized URLs with scheme, domain, and path options
  - `company`: Generate anonymized company names with type (corporation/llc/inc) and suffix options
  - `masking`: Partial masking of sensitive data with preserve_start, preserve_end, mask_char options
  - All new fakers are registered in `FakerType` enum and `FakerFactory`
  - Total fakers available: 14 (8 original + 6 new)

- **Enhanced Demos**: Added 4 new entities with complete CRUD interfaces
  - `Product` entity: Demonstrates name, url, date fakers (10 products)
    - Complete CRUD: ProductController, ProductType form, templates (index, show, new, edit)
  - `Order` entity: Demonstrates service, address, date, email fakers with patterns (13 orders)
    - Complete CRUD: OrderController, OrderType form, templates (index, show, new, edit)
  - `Invoice` entity: Demonstrates masking, company, iban, service fakers (8 invoices)
    - Complete CRUD: InvoiceController, InvoiceType form, templates (index, show, new, edit)
  - `Employee` entity: Demonstrates username, date, company fakers with exclusion patterns (12 employees)
    - Complete CRUD: EmployeeController, EmployeeType form, templates (index, show, new, edit)
  - All entities include `AnonymizableTrait` for anonymization tracking
  - Comprehensive fixtures with realistic test data
  - Updated navigation menu with all entities organized by categories
  - Added anonymization field alerts in all entity list views explaining which fields are anonymized

- **Custom Service Faker Example**: Added example service in demos
  - `CustomReferenceFaker`: Example service implementing `FakerInterface`
  - Demonstrates how to create custom anonymizers
  - Used in Customer and Order entities
  - Available in all demo projects (Symfony 6, 7, 8)

#### Breaking Changes

None - This is a backward-compatible feature release.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Verify installation**:
   ```bash
   php bin/console list nowo:anonymize
   ```

4. **Update your entities** (optional):
   - You can now use the new faker types in your `#[AnonymizeProperty]` attributes
   - See [README.md](../README.md) for examples of each faker type

#### Notes

- No configuration changes required
- New fakers are automatically available after update
- Existing anonymization configurations continue to work unchanged
- You can start using new faker types immediately in your entities
- See [ROADMAP.md](ROADMAP.md) for planned future fakers

### Upgrading to 0.0.10

**Release Date**: 2026-01-19

#### What's New

- **Doctrine DBAL Compatibility**: Fixed deprecation warnings
  - Replaced deprecated `quoteIdentifier()` with `quoteSingleIdentifier()`
  - Compatible with both Doctrine DBAL 2.x and 3.x
  - No functional changes, only deprecation fixes

#### Breaking Changes

None - This is a backward-compatible bug fix release.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Verify installation**:
   ```bash
   php bin/console list nowo:anonymize
   ```

#### Notes

- No configuration changes required
- This fix resolves deprecation warnings in Doctrine DBAL 3.x
- All functionality remains the same

### Upgrading to 0.0.9

**Release Date**: 2026-01-19

#### What's New

- **Bug Fixes**: Fixed critical issues in AnonymizeService
  - Fixed `quote()` method to handle integer values correctly
  - Resolves errors when anonymizing entities with integer IDs
  - Improved database compatibility

- **Demo Improvements**: Enhanced demo project
  - Expanded fixtures with more test data
  - Better PostgreSQL compatibility
  - More comprehensive examples

#### Breaking Changes

None - This is a backward-compatible bug fix release.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Verify installation**:
   ```bash
   php bin/console list nowo:anonymize
   ```

#### Notes

- No configuration changes required
- If you encounter errors with integer IDs, this fix resolves them
- Demo projects have been updated with more comprehensive test data

### Upgrading to 0.0.8

**Release Date**: 2026-01-19

#### What's New

- **GitHub Release Workflow**: Fixed release creation to mark as latest
  - Added `make_latest: !isPrerelease` parameter to `createRelease` call
  - New releases are now automatically marked as latest
  - Ensures consistency between release creation and update workflows

- **Documentation**: Enhanced upgrade guide
  - Added complete upgrade instructions for v0.0.7
  - Updated compatibility table with all versions
  - Improved documentation consistency

#### Breaking Changes

None - This is a backward-compatible update.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

#### Notes

- No configuration changes required
- This is primarily a workflow and documentation update

### Upgrading to 0.0.7

**Release Date**: 2026-01-19

#### What's New

- **SchemaService**: New service for checking database schema information
  - `hasAnonymizedColumn()` method to check if anonymized column exists
  - `hasColumn()` generic method to check any column existence
  - Service is autowired and available for dependency injection
  - Comprehensive test coverage with 8 test cases

- **Code Improvements**: Refactored demo controllers to use SchemaService
  - Removed duplicate code from demo controllers
  - Improved code organization and reusability
  - Better separation of concerns

- **Documentation**: Enhanced demo documentation
  - All demo texts translated to English
  - Complete documentation of anonymized column feature
  - Better examples and instructions

#### Breaking Changes

None - This is a backward-compatible update.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Verify installation**:
   ```bash
   php bin/console list nowo:anonymize
   ```

#### Notes

- SchemaService is automatically available via dependency injection
- No configuration changes required
- If you have custom code checking for `anonymized` column, consider using SchemaService instead

### Upgrading to 0.0.6

**Release Date**: 2026-01-19

#### What's New

- **Symfony 8 Compatibility**: Full support for Symfony 8.0
  - Updated `doctrine/doctrine-bundle` constraint to support both 2.x and 3.x
  - Symfony 8 requires doctrine-bundle 3.x, while Symfony 6/7 use 2.x
  - Bundle now compatible with all Symfony versions (6.1+, 7.0, 8.0)

#### Breaking Changes

None - This is a backward-compatible update.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

3. **Verify installation**:
   ```bash
   php bin/console list nowo:anonymize
   ```

#### Notes

- If you're using Symfony 8, ensure you have `doctrine/doctrine-bundle` ^3.0 installed
- Symfony Flex will automatically resolve the correct version
- No configuration changes required

### Upgrading to 0.0.5

**Release Date**: 2026-01-19

#### What's New

- **Doctrine Bundle Compatibility**: Improved compatibility with Symfony 8
  - Updated `doctrine/doctrine-bundle` constraint from `^2.15` to `^2.8`
  - Allows broader compatibility across Symfony 6, 7, and 8
  - Symfony Flex can now resolve compatible versions automatically

#### Breaking Changes

None - This is a backward-compatible update.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

### Upgrading to 0.0.4

**Release Date**: 2026-01-19

#### What's New

- **Anonymized Column Tracking**: New feature to track which records have been anonymized
  - `AnonymizableTrait`: Trait to add `anonymized` boolean field to entities
  - `nowo:anonymize:generate-column-migration` command: Generates SQL migrations
  - Automatic flag setting: Records are automatically marked as anonymized

#### Breaking Changes

None - This is a backward-compatible feature addition.

#### Migration Steps

1. **Update the bundle**:
   ```bash
   composer update nowo-tech/anonymize-bundle
   ```

2. **Add AnonymizableTrait to your entities** (optional):
   ```php
   use Nowo\AnonymizeBundle\Trait\AnonymizableTrait;

   #[ORM\Entity]
   #[Anonymize]
   class User
   {
       use AnonymizableTrait;
       // ... rest of your entity
   }
   ```

3. **Generate migration for the `anonymized` column**:
   ```bash
   php bin/console nowo:anonymize:generate-column-migration
   ```

4. **Apply the generated SQL migration** to your database(s)

5. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

6. **Test anonymization** - Records will now be automatically marked:
   ```bash
   php bin/console nowo:anonymize:run --dry-run
   ```

#### New Command: `nowo:anonymize:generate-column-migration`

This command scans all entities using `AnonymizableTrait` and generates SQL migrations to add the `anonymized` column.

**Usage**:
```bash
# Generate migrations for all connections
php bin/console nowo:anonymize:generate-column-migration

# Generate migrations for specific connections
php bin/console nowo:anonymize:generate-column-migration --connection default

# Output SQL to a file
php bin/console nowo:anonymize:generate-column-migration --output migrations/add_anonymized_column.sql
```

**Options**:
- `--connection, -c`: Process only specific connections (can be used multiple times)
- `--output, -o`: Output SQL to a file instead of console

#### Using AnonymizableTrait

The `AnonymizableTrait` provides:
- An `anonymized` boolean field (default: `false`)
- `isAnonymized()`: Check if a record has been anonymized
- `setAnonymized(bool)`: Manually set anonymization status

**Example**:
```php
use Nowo\AnonymizeBundle\Trait\AnonymizableTrait;

#[ORM\Entity]
#[Anonymize]
class User
{
    use AnonymizableTrait;
    
    // ... your properties
}

// After anonymization, check status:
$user = $entityManager->find(User::class, 1);
if ($user->isAnonymized()) {
    // This record has been anonymized
}
```

**Query anonymized records**:
```sql
SELECT * FROM users WHERE anonymized = true;
```

#### Migration Workflow

1. Add `AnonymizableTrait` to your entities
2. Run `nowo:anonymize:generate-column-migration` to generate SQL
3. Review and apply the generated SQL to your database(s)
4. Run anonymization - records will be automatically marked

### Installing the bundle (first-time install)

This section applies when installing the bundle for the first time (no prior version).

#### What's New

- **Initial release**: Complete database anonymization functionality for Symfony
  - Attribute-based configuration system
  - Support for multiple Doctrine connections
  - Multiple faker types with customization options
  - Weight-based processing order
  - Pattern matching for selective anonymization
  - Comprehensive statistics and reporting
  - Dry-run mode for safe testing

#### Breaking Changes

N/A - This is the initial release.

#### Migration Steps

1. **Install the bundle**:
   ```bash
   composer require nowo-tech/anonymize-bundle
   ```

2. **Register the bundle** in `config/bundles.php` **only for dev and test environments**:
   ```php
   return [
       // ...
       Nowo\AnonymizeBundle\AnonymizeBundle::class => ['dev' => true, 'test' => true],
   ];
   ```

3. **Configure the bundle** (optional - uses defaults if not configured):
   ```yaml
   # config/packages/dev/nowo_anonymize.yaml
   nowo_anonymize:
       locale: 'en_US'
       connections: []
       dry_run: false
       batch_size: 100
   ```

4. **Mark entities for anonymization**:
   ```php
   use Nowo\AnonymizeBundle\Attribute\Anonymize;
   use Nowo\AnonymizeBundle\Attribute\AnonymizeProperty;

   #[Anonymize]
   class User
   {
       #[AnonymizeProperty(type: 'email', weight: 1)]
       private string $email;

       #[AnonymizeProperty(type: 'name', weight: 2)]
       private string $firstName;
   }
   ```

5. **Clear cache**:
   ```bash
   php bin/console cache:clear
   ```

6. **Test anonymization** (dry-run mode):
   ```bash
   php bin/console nowo:anonymize:run --dry-run
   ```

7. **Run anonymization**:
   ```bash
   php bin/console nowo:anonymize:run
   ```

#### Configuration Options

The bundle supports the following configuration options:

```yaml
nowo_anonymize:
    # Default locale for Faker generators
    locale: 'en_US'
    
    # Specific connections to process (empty = all connections)
    connections: []
    
    # Default dry-run mode (can be overridden via command option)
    dry_run: false
    
    # Batch size for processing records
    batch_size: 100
```

#### Faker Types

The bundle supports the following faker types:

- `email` - Email addresses
- `name` - First names
- `surname` - Last names
- `age` - Ages (with min/max options)
- `phone` - Phone numbers
- `iban` - IBAN codes (with country option)
- `credit_card` - Credit card numbers
- `service` - Custom service (requires service name)

#### Example Usage

**Basic Entity Configuration**:
```php
#[Anonymize]
class User
{
    #[AnonymizeProperty(type: 'email', weight: 1)]
    private string $email;

    #[AnonymizeProperty(type: 'name', weight: 2)]
    private string $firstName;

    #[AnonymizeProperty(type: 'surname', weight: 3)]
    private string $lastName;
}
```

**With Pattern Matching**:
```php
#[Anonymize]
class Customer
{
    #[AnonymizeProperty(
        type: 'email',
        weight: 1,
        includePatterns: ['status' => 'active'],
        excludePatterns: ['id' => '1']
    )]
    private string $email;
}
```

**With Custom Options**:
```php
#[AnonymizeProperty(
    type: 'age',
    weight: 4,
    options: ['min' => 18, 'max' => 100]
)]
private int $age;

#[AnonymizeProperty(
    type: 'iban',
    weight: 6,
    options: ['country' => 'ES']
)]
private string $iban;
```

**With Custom Service**:
```php
#[AnonymizeProperty(
    type: 'service',
    weight: 8,
    service: 'app.custom_anonymizer'
)]
private string $customField;
```

## Troubleshooting Upgrades

### Common Issues

#### Issue: "Unrecognized option" error after upgrade

**Solution**: Clear Symfony cache and update composer dependencies:
```bash
php bin/console cache:clear
composer update nowo-tech/anonymize-bundle
```

#### Issue: Configuration validation errors

**Solution**: Check your configuration against the latest documentation:
```bash
php bin/console debug:config nowo_anonymize
```

#### Issue: Services not found after upgrade

**Solution**: Clear cache and rebuild container:
```bash
php bin/console cache:clear
php bin/console cache:warmup
```

#### Issue: Entities not being anonymized

**Solution**: 
1. Verify entities have the `#[Anonymize]` attribute
2. Verify properties have the `#[AnonymizeProperty]` attribute
3. Check that entities are mapped in Doctrine:
   ```bash
   php bin/console doctrine:mapping:info
   ```
4. Run in dry-run mode to see what would be anonymized:
   ```bash
   php bin/console nowo:anonymize:run --dry-run
   ```

#### Issue: Pattern matching not working

**Solution**:
1. Verify pattern syntax matches your database column names
2. Check that patterns use the correct data types (strings, numbers)
3. Test patterns in dry-run mode first
4. Review the PatternMatcher documentation

#### Issue: Custom service faker not working

**Solution**:
1. Verify the service exists and is public:
   ```bash
   php bin/console debug:container app.custom_anonymizer
   ```
2. Ensure the service implements `FakerInterface` or has a `generate()` method
3. Check service configuration in `config/services.yaml`

### Getting Help

If you encounter issues during upgrade:

1. Check the [CHANGELOG.md](CHANGELOG.md) for known issues
2. Review the [CONFIGURATION.md](CONFIGURATION.md) for configuration examples
3. Review the [INSTALLATION.md](INSTALLATION.md) for installation instructions
4. Open an issue on [GitHub](https://github.com/nowo-tech/AnonymizeBundle/issues)

## Version Compatibility

| Bundle Version | Symfony Version | PHP Version | Doctrine Bundle | Features |
|---------------|-----------------|-------------|-----------------|----------|
| 1.0.23+       | 6.1+, 7.0, 8.0  | 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | PHP 8.2 minimum; EmailFaker ensure_unique, export unlink fix, Spec Kit baseline |
| 1.0.12–1.0.22 | 6.1+, 7.0, 8.0  | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | Chunked processing (batch_size), transaction per chunk, EntityAnonymizerServiceInterface supportsBatch/anonymizeBatch (breaking: implement 3 methods) |
| 1.0.11        | 6.1+, 7.0, 8.0  | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | UtmFaker min/max length after format, test/CI compatibility |
| 1.0.10        | 6.1+, 7.0, 8.0  | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | anonymizeService-only entities (no AnonymizeProperty required) |
| 1.0.9         | 6.1+, 7.0, 8.0  | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | FakerFactory/PreFlightCheckService explicit DI, no synthetic kernel usage, --entity without -e, demo Makefiles aligned |
| 1.0.8         | 6.1+, 7.0, 8.0  | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | --entity option for nowo:anonymize:run, FakerFactory alias and doc for app services |
| 1.0.7         | 6.1+, 7.0, 8.0  | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | DBAL 4–compatible identifier quoting via platform, CI tests on PHP 8.1 |
| 1.0.6         | 6.1+, 7.0, 8.0  | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | PostgreSQL boolean TRUE/FALSE for `anonymized` column, ROADMAP adoption strategy |
| 1.0.5         | 6.1+, 7.0, 8.0  | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | anonymizeService, truncate by discriminator, Doctrine ORM 3 discriminatorColumn, UtmFaker campaign min_length, demo notification breadcrumb fix |
| 1.0.4         | 6.1+, 7.0, 8.0  | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | Map faker, demo AnonymizePropertySubscriber, FakerFactory FakerType keys, UtmFaker term min_length fix |
| 0.0.25+       | 6.1+, 7.0, 8.0  | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | Fixed FakerFactory autowiring error |
| 0.0.24        | 6.1+, 7.0, 8.0  | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | Simplified services.yaml, complete documentation update |
| 0.0.23        | 6.1+, 7.0, 8.0  | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | Standardized faker API with original_value, #[Autowire] attributes |
| 0.0.10-0.0.22 | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | Doctrine DBAL 3.x compatibility, Deprecation fixes |
| 0.0.9         | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | Bug fixes, Improved demo, PostgreSQL compatibility |
| 0.0.8         | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | Release workflow fix, Documentation improvements |
| 0.0.7         | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | SchemaService, Improved code organization, Enhanced documentation |
| 0.0.6         | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 \|\| ^3.0 | Full Symfony 8 support, Anonymized column tracking, Multiple faker types, Pattern matching, Statistics |
| 0.0.5         | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 | Improved Symfony 8 compatibility |
| 0.0.4         | 6.0, 7.0, 8.0   | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 | Anonymized column tracking |
| 0.0.3         | 6.0, 7.0        | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 | Comprehensive tests, Faker services, PSR-11 |
| 0.0.2         | 6.0, 7.0        | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 | Autowiring fixes |
| 0.0.1         | 6.0, 7.0        | 8.1, 8.2, 8.3, 8.4, 8.5 | ^2.8 | Initial release |

## Additional Resources

- [CHANGELOG.md](CHANGELOG.md) - Complete version history
- [CONFIGURATION.md](CONFIGURATION.md) - Detailed configuration guide
- [INSTALLATION.md](INSTALLATION.md) - Installation instructions
- [README.md](../README.md) - Main documentation

## Notes

- Always test anonymization in dry-run mode first
- Always backup your database before running anonymization
- Review breaking changes in the changelog before upgrading
- The bundle maintains backward compatibility within major versions (1.x.x)
- Pattern matching is case-sensitive and must match database column names exactly
- Weight values determine processing order (lower weights are processed first)
- Properties without weights are processed last, in alphabetical order
