# Configuration Guide

> ⚠️ **Important**: This bundle is **development-only** and should **never** be installed or used in production environments. The command includes built-in protection that prevents execution outside of dev/test environments.

> 📋 **Requirements**: This bundle requires **Symfony 6.4 or higher** (Symfony 6.0–6.3 are not supported). See [INSTALLATION.md](INSTALLATION.md) for complete requirements.

## Table of contents

- [Configuration File](#configuration-file)
- [Configuration Options](#configuration-options)
  - [locale](#locale)
  - [connections](#connections)
  - [dry_run](#dry_run)
  - [batch_size](#batch_size)
  - [history_dir](#history_dir)
  - [export](#export)
  - [hash_preserve](#hash_preserve)
  - [environment_protection](#environment_protection)
  - [entities (since 1.5)](#entities-since-15)
- [Environment-Specific Configuration](#environment-specific-configuration)
- [Runtime settings (REQ-RUNTIME-004)](#runtime-settings-req-runtime-004)
- [Command-Line Overrides](#command-line-overrides)
- [Using FakerFactory in your own services](#using-fakerfactory-in-your-own-services)
- [Available Commands](#available-commands)
- [Pattern Matching](#pattern-matching)
  - [Entity-Level Patterns](#entity-level-patterns)
  - [Property-Level Patterns](#property-level-patterns)
  - [Pattern Combination Logic](#pattern-combination-logic)
  - [Pattern Operators](#pattern-operators)
  - [Multiple configs (OR between sets)](#multiple-configs-or-between-sets)
  - [Relationship Patterns](#relationship-patterns)
- [Event System](#event-system)
  - [Available Events](#available-events)
  - [Example: Event Listener](#example-event-listener)
  - [Example: Event Subscriber](#example-event-subscriber)
- [Available Faker Types](#available-faker-types)

## Configuration File

> 📍 **Location**: The configuration file should be located at `config/packages/dev/nowo_anonymize.yaml` (since this bundle is development-only).

> ⚠️ **Important**: The configuration file is **only automatically created** when:
> - The bundle is installed from **Packagist** (not from a local repository or private repository)
> - **Symfony Flex** is enabled and can access the official Symfony recipes repository
> - The recipe is published in the Symfony recipes repository
>
> If the file was not created automatically, you need to **manually create** it.

The bundle configuration is defined in `config/packages/dev/nowo_anonymize.yaml`:

```yaml
nowo_anonymize:
    locale: 'en_US'              # Locale for Faker generator
    connections: []              # Specific connections to process (empty = all)
    dry_run: false              # Dry-run mode (default: false)
    batch_size: 100             # Batch size for processing records
    stats_output_dir: '%kernel.project_dir%/var/stats'  # Output directory for statistics (JSON/CSV)
    history_dir: '%kernel.project_dir%/var/anonymize_history'  # Directory for anonymization history
    export:                      # Database export configuration
        enabled: false           # Enable export functionality
        output_dir: '%kernel.project_dir%/var/exports'  # Output directory
        filename_pattern: '{connection}_{database}_{date}_{time}.{format}'  # Filename pattern
        compression: gzip        # Compression format: none, gzip, bzip2, zip
        connections: []          # Specific connections to export (empty = all)
        auto_gitignore: true     # Automatically update .gitignore
        timeout: 180             # Subprocess timeout seconds (REQ-RUNTIME-001)
    environment_protection:      # Guards for CLI misuse (REQ-SEC-004)
        blocked_dsn_substrings:  # Case-insensitive; matched against DATABASE_URL / MONGODB_URL + hosts
            - '://prod'
            - '@prod.'
            - '.prod.'
            - 'prod.'
            - 'production.'
            - '/production'
            - 'live.'
            - '.live.'
            - '@live.'
```

## Configuration Options

### locale

**Type**: `string`  
**Default**: `'en_US'`  
**Description**: Locale for the Faker generator. This determines the language and format of generated anonymized data.

**Examples**:
- `'en_US'` - English (United States)
- `'es_ES'` - Spanish (Spain)
- `'fr_FR'` - French (France)
- `'de_DE'` - German (Germany)

### connections

**Type**: `array<string>`  
**Default**: `[]`  
**Description**: Array of Doctrine connection names to process. If empty, all connections will be processed.

**Example**:
```yaml
nowo_anonymize:
    connections:
        - default
        - secondary
```

### dry_run

**Type**: `boolean`  
**Default**: `false`  
**Description**: If `true`, the command will only show what would be anonymized without making any changes to the database. Useful for testing and previewing changes.

**Example**:
```yaml
nowo_anonymize:
    dry_run: true
```

### batch_size

**Type**: `integer`  
**Default**: `100`  
**Description**: Number of records processed per batch. Records are loaded from the database in chunks of this size (using `LIMIT`/`OFFSET` with an `ORDER BY` on the primary key) so memory usage stays bounded. All updates for a batch are committed in a single transaction, so larger batches mean fewer commits and often better throughput; smaller batches use less memory.

**Example**:
```yaml
nowo_anonymize:
    batch_size: 50
```

### history_dir

**Type**: `string`  
**Default**: `'%kernel.project_dir%/var/anonymize_history'`  
**Description**: Directory where anonymization history will be stored. History includes metadata and statistics for each anonymization run.

**Example**:
```yaml
nowo_anonymize:
    history_dir: '%kernel.project_dir%/var/anonymize_history'
```

**Note**: The history directory is automatically created if it doesn't exist. Each anonymization run is saved as a JSON file with metadata and statistics.

### export

**Type**: `array`  
**Default**: `disabled` (must be explicitly enabled)  
**Description**: Configuration for database export functionality.

**Sub-options**:

- **`enabled`** (boolean, default: `false`): Enable export functionality. `nowo:anonymize:export-db` refuses to run while this is `false`
- **`output_dir`** (string, default: `'%kernel.project_dir%/var/exports'`): Directory where exports will be saved
- **`filename_pattern`** (string, default: `'{connection}_{database}_{date}_{time}.{format}'`): Filename pattern with placeholders:
  - `{connection}` - Connection name
  - `{database}` - Database name
  - `{date}` - Current date (Y-m-d format)
  - `{time}` - Current time (H-i-s format)
  - `{format}` - File extension (sql, sqlite, bson)
- **`compression`** (string, default: `'gzip'`): Compression format. Options: `none`, `gzip`, `bzip2`, `zip`
- **`connections`** (array, default: `[]`): Connections exported when `--connection` is not given. Empty array means all connections; `--connection` always takes precedence
- **`auto_gitignore`** (boolean, default: `true`): Automatically create/update `.gitignore` to exclude export directory
- **`timeout`** (integer, default: `180`): Hard timeout in **seconds** for `mysqldump` / `pg_dump` / `mongodump` / compression subprocesses (**REQ-RUNTIME-001**). Applied as Symfony Process wall-clock **and** idle timeout; on expiry the process is stopped. Keep this value **below** PHP `max_execution_time` and the HTTP server write timeout (see [DEMO-FRANKENPHP.md](DEMO-FRANKENPHP.md#timeouts-req-runtime-001)).

**Example**:
```yaml
nowo_anonymize:
    export:
        enabled: true
        output_dir: '%kernel.project_dir%/var/exports'
        filename_pattern: '{connection}_{database}_{date}_{time}.{format}'
        compression: gzip
        connections: []  # Export all connections
        auto_gitignore: true
        timeout: 180
```

**Filename Pattern Examples**:
```yaml
# Simple pattern
filename_pattern: '{database}_{date}.{format}'

# With connection and time
filename_pattern: '{connection}_{database}_{date}_{time}.{format}'

# Custom format
filename_pattern: 'backup_{database}_{date}.{format}'
```

**Compression Notes**:
- `gzip`: Requires `gzip` command (usually pre-installed on Linux/Mac)
- `bzip2`: Requires `bzip2` command (usually pre-installed on Linux/Mac)
- `zip`: Requires PHP `ZipArchive` extension (usually pre-installed)
- `none`: No compression applied

The export command will automatically detect available compression tools and fall back gracefully if a tool is not available.

### hash_preserve

Key for the `hash_preserve` faker, a keyed **HMAC** (SHA-256 / SHA-512). Its output is deterministic, so it is **pseudonymous, not anonymous**: whoever holds the key can confirm a guessed value.

```yaml
nowo_anonymize:
    hash_preserve:
        key: '%env(NOWO_ANONYMIZE_HASH_KEY)%'   # null (default) reads NOWO_ANONYMIZE_HASH_KEY
```

| Option | Default | Description |
|--------|---------|-------------|
| `hash_preserve.key` | `null` → `%env(default::NOWO_ANONYMIZE_HASH_KEY)%` | Dedicated secret, at least 32 characters (`php -r 'echo bin2hex(random_bytes(32));'`). Keep it in `.env.local` or a secret store, never in the repository. Without a usable key (missing, shorter than 32 characters, or a placeholder such as `changeme`) `hash_preserve` fails instead of producing unkeyed hashes. `kernel.secret` is no longer used. |
| `hash_preserve.default_salt` | `null` | **Deprecated** (1.3) alias of `key`. |

### environment_protection


**Type**: `array`  
**Default**: denylist enabled with common production markers  
**Description**: Extra CLI guards so commands refuse to run against production-like DSNs even when `kernel.environment` is `dev` or `test` (for example `bin/console --env=dev` pointed at a prod database). See [SECURITY.md](SECURITY.md).

**Sub-options**:

- **`blocked_dsn_substrings`** (array of strings): Case-insensitive substrings matched against `DATABASE_URL`, `DATABASE_URL_DEFAULT`, `MONGODB_URL`, `MONGODB_URI`, and the URL host/path. Default includes markers such as `prod.`, `production.`, `live.`, etc. Set to `[]` only in controlled local/CI setups where those substrings appear in non-production DSNs.

**Example**:
```yaml
nowo_anonymize:
    environment_protection:
        blocked_dsn_substrings:
            - 'prod.'
            - 'mycompany-prod'
```

### entities (since 1.5)

**Type**: `map` keyed by entity FQCN  
**Default**: `{}` (nothing selected by configuration; attributes work as before)  
**Description**: Selects what is anonymized **without attributes**, for a plain-PHP domain mapped in XML (DDD /
hexagonal hosts). Each entry takes the settings of `#[Anonymize]`, and `properties` takes those of
`#[AnonymizeProperty]`, keyed by Doctrine field name (`embedProperty.field` for an embedded value object, mapped in
XML or with attributes). Attributes win: a class with `#[Anonymize]` uses the attribute's entity settings, and an
`#[AnonymizeProperty]` replaces the configured entry for the same field; the other configured fields are added.

| Key | Default | Description |
| --- | --- | --- |
| `connection` | `null` | Doctrine connection name (`null`: every processed connection). |
| `include_patterns` / `exclude_patterns` | `[]` | Entity-level patterns, same format as the attribute. |
| `anonymize_service` | `null` | Service id implementing `RowAnonymizerInterface` (since 1.6; or the deprecated `EntityAnonymizerServiceInterface`). |
| `truncate` / `truncate_order` | `false` / `null` | As on the attribute. |
| `mark_anonymized` | `false` | Set the table's `anonymized` column (when it exists) on every anonymized row, as `AnonymizableTrait` does; `nowo:anonymize:generate-column-migration` covers these entities too. |
| `properties.<field>.type` | required | Faker type (see [Available Faker Types](#available-faker-types)). |
| `properties.<field>.weight` / `service` / `options` / `include_patterns` / `exclude_patterns` | `null` / `null` / `[]` / `[]` / `[]` | As on `#[AnonymizeProperty]`. |

Every key must be an existing class written with its exact letter case (checked at container build). A configured
field that matches no property, and a pattern key that is not a column of the table (or `association.field` of a
to-one relation), are reported by the pre-flight checks and stop the run. Pattern keys ignore letter case (PostgreSQL
returns an unquoted camelCase column in lower case); on a JOINED inheritance child only its own table's columns count. To read the selection from somewhere else, alias
`Nowo\AnonymizeBundle\Metadata\AnonymizeMetadataProviderInterface` to your own service.

**Example**:
```yaml
nowo_anonymize:
    entities:
        App\Domain\Patient\Patient:
            exclude_patterns: { status: 'keep' }
            mark_anonymized: true
            properties:
                email: { type: email, weight: 1 }
                fullName: { type: name }
                contact.phone: { type: phone }     # embedded value object (XML <embedded name="contact">)
```

## Environment-Specific Configuration

> ⚠️ **Important**: This bundle should **only** be configured for `dev` and `test` environments. Never configure it for production.

You can override configuration for specific environments:

```yaml
# config/packages/dev/nowo_anonymize.yaml
nowo_anonymize:
    dry_run: true  # Always use dry-run in development

# config/packages/test/nowo_anonymize.yaml
nowo_anonymize:
    batch_size: 50  # Smaller batch size for testing
```

## Runtime settings (REQ-RUNTIME-004)

**None DB-capable; every setting is env-only.** This is the documentation-only path of REQ-RUNTIME-004 (rule 6). The
bundle has no web interface: its settings are defaults of development console commands that rewrite or export the very
database a stored value would be read from. The rest are guards, keys and wiring.

| Key | Type | Default | Secret | Env-only | Why env-only |
| --- | --- | --- | --- | --- | --- |
| `hash_preserve.key` | string\|null | `null` (reads `NOWO_ANONYMIZE_HASH_KEY`) | **yes** | yes | **key of the application itself**: HMAC key of the pseudonyms; whoever holds it can confirm a guessed value |
| `hash_preserve.default_salt` | string\|null | `null` | **yes** | yes | deprecated alias of `hash_preserve.key` |
| `environment_protection.blocked_dsn_substrings` | list | see [environment_protection](#environment_protection) (9 markers) | no | yes | **security control**: stops the commands on a production database; a value read from that database could lift it |
| `connections` | list | `[]` (every connection) | no | yes | which databases the commands rewrite; read before any of them is opened |
| `dry_run` | bool | `false` | no | yes | **security control**: whether the run changes data |
| `locale`, `batch_size` | string / int (≥ 1) | `en_US` / `100` | no | yes | console default; the same command rewrites the database a stored value would come from |
| `stats_output_dir`, `history_dir` | string | `%kernel.project_dir%/var/stats` / `%kernel.project_dir%/var/anonymize_history` | no | yes | path on disk the commands write to |
| `export.enabled` | bool | `false` | no | yes | **security control**: whether a copy of a database may be written to disk |
| `export.output_dir`, `.filename_pattern`, `.auto_gitignore` | string / string / bool | `%kernel.project_dir%/var/exports` / `{connection}_{database}_{date}_{time}.{format}` / `true` | no | yes | **security control**: where the copy is written and whether it is kept out of Git |
| `export.connections` | list | `[]` (every connection) | no | yes | which databases are exported; read before any of them is opened |
| `export.compression`, `.timeout` | enum / int (≥ 1, s) | `gzip` / `180` | no | yes | console default and resource limit of the export processes |
| `entities.<class>.connection`, `.include_patterns`, `.exclude_patterns`, `.mark_anonymized` | string\|null / map / map / bool | `null` / `[]` / `[]` / `false` | no | yes | **security control**: which rows are anonymized; the class names are checked when the container is built |
| `entities.<class>.anonymize_service`, `.truncate`, `.truncate_order` | string\|null / bool / int\|null | `null` / `false` / `null` | no | yes | compile-time wiring (service id) and whether a table is emptied |
| `entities.<class>.properties.<field>.type`, `.weight`, `.service`, `.options`, `.include_patterns`, `.exclude_patterns` | string / int\|null / string\|null / map / map / map | required / `null` / `null` / `[]` / `[]` / `[]` | no | yes | **security control**: which fields are anonymized and how |

## Command-Line Overrides

All configuration options can be overridden via command-line options:

```bash
# Override locale
php bin/console nowo:anonymize:run --locale en_US

# Override connections
php bin/console nowo:anonymize:run --connection default

# Process only specific entity/entities (e.g. to test anonymizeService or events)
php bin/console nowo:anonymize:run --entity "App\Entity\SmsNotification"

# Enable dry-run
php bin/console nowo:anonymize:run --dry-run

# Override batch size
php bin/console nowo:anonymize:run --batch-size 50

# Disable progress bar
php bin/console nowo:anonymize:run --no-progress

# Enable verbose mode
php bin/console nowo:anonymize:run --verbose

# Enable debug mode
php bin/console nowo:anonymize:run --debug
```

Command-line options take precedence over configuration file values.

## Using FakerFactory in your own services

The bundle registers the faker factory as service `nowo_anonymize.faker_factory` and aliases both `Nowo\AnonymizeBundle\Faker\FakerFactory` and `Nowo\AnonymizeBundle\Faker\FakerFactoryInterface` to it, so you can autowire it by type in your own services (e.g. custom anonymizers or helpers that need to generate fake data). Prefer type-hinting `FakerFactoryInterface`.

```php
use Nowo\AnonymizeBundle\Faker\FakerFactoryInterface;

final class FileService
{
    public function __construct(private FakerFactoryInterface $fakerFactory)
    {
    }
}
```

**Important:** The bundle is loaded only in `dev` and `test`. Any service that depends on `FakerFactory` must be registered only in those environments; otherwise you get *"no such service exists"* when the container is built (e.g. in prod the bundle is not loaded, so `FakerFactory` is not in the container).

**Option 1 – Register your service only in dev/test (recommended)**

Register the service that needs `FakerFactory` in a file that is loaded only in dev and test. For example, create `config/services/dev/services.yaml` (and optionally `config/services/test/services.yaml` with the same content):

```yaml
# config/services/dev/services.yaml
services:
    App\Service\Anonymize\FileService:
        autowire: true
        # FakerFactory / FakerFactoryInterface are autowired by type
```

That way the service is only compiled when the bundle is loaded (dev/test), and the "no such service exists" error is avoided.

**Option 2 – Explicit service id**

Before the autowiring aliases were added, the factory had to be injected explicitly. This still works:

```yaml
App\Service\Anonymize\FileService:
    arguments:
        $fakerFactory: '@nowo_anonymize.faker_factory'
```

## Available Commands

The bundle provides six console commands. See [COMMANDS.md](COMMANDS.md) for detailed command documentation, options, and examples.

## Pattern Matching

The bundle supports **two-level pattern matching** for fine-grained control over anonymization:

### Entity-Level Patterns

Defined in the `#[Anonymize]` attribute, these patterns determine if a **record** is a candidate for anonymization.

**Syntax**:
```php
#[Anonymize(
    includePatterns: ['column' => 'pattern'],
    excludePatterns: ['column' => 'pattern'],
    anonymizeService: null,    // Optional: service id implementing RowAnonymizerInterface (or the deprecated EntityAnonymizerServiceInterface)
    truncate: false,          // Optional: empty table before anonymization
    truncate_order: null      // Optional: order for truncation (lower = earlier)
)]
```

**Behavior**:
- If patterns match → Record is a candidate (properties are evaluated, or service is called if `anonymizeService` is set)
- If patterns don't match → **Entire record is skipped** (nothing is anonymized)
- If no patterns defined → All records are candidates
- If `anonymizeService` is set → The given service is called for each record instead of applying `AnonymizeProperty`; the service must implement `RowAnonymizerInterface` (since 1.6; the deprecated `EntityAnonymizerServiceInterface` still works until 2.0) and return `[ column => value ]` for updates. See [USAGE.md](USAGE.md#anonymizing-via-a-custom-service-anonymizeservice).
- If `truncate: true` → Table (or for polymorphic entities only rows with this entity's discriminator) is emptied **BEFORE** anonymization (executed first). For Doctrine STI/CTI, only rows matching the entity's discriminator value are deleted; for normal entities the whole table is truncated.
- If `truncate_order` is set → Tables are truncated in order (lower numbers = earlier)
- If `truncate_order` is null → Tables are truncated alphabetically after explicit orders

### Property-Level Patterns

Defined in the `#[AnonymizeProperty]` attribute, these patterns determine if a **property** should be anonymized.

**Syntax**:
```php
#[AnonymizeProperty(
    type: 'email',
    includePatterns: ['column' => 'pattern'],
    excludePatterns: ['column' => 'pattern']
)]
```

**Behavior**:
- Only evaluated when the record is already a candidate (entity patterns matched)
- If patterns match → Property is anonymized
- If patterns don't match → Property is skipped (left unchanged)
- If no patterns defined → Property is anonymized (when record is candidate)

### Pattern Combination Logic

The anonymization decision follows this flow:

```
1. Check entity-level patterns
   ├─ NO match → Skip entire record (nothing anonymized)
   └─ YES match → Continue to step 2

2. For each property with #[AnonymizeProperty]:
   ├─ Check property-level patterns
   │  ├─ NO match → Skip this property (leave unchanged)
   │  └─ YES match → Anonymize this property
   └─ If no patterns → Anonymize this property
```

**Key Points**:
- Entity patterns act as a **gate**: if they don't match, nothing happens
- Property patterns act as a **filter**: they determine which properties are anonymized
- Both must match (when defined) for anonymization to occur
- Exclusions take precedence over inclusions at both levels

### Pattern Operators

- **Comparison**: `>`, `>=`, `<`, `<=`, `=`, `!=`, `<>`
- **SQL LIKE**: `%` wildcard (e.g., `'%@example.com'`)
- **OR Operator**: `|` for multiple values in a string (e.g., `'active|inactive'`)
- **Array of options**: value can be an array of strings (OR: match if any option matches), e.g. `'email' => ['%@nowo.tech', 'operador@example.com']`
- **Relationship Access**: Dot notation for related entities (e.g., `'type.name'`, `'customer.status'`)

### Multiple configs (OR between sets)

You can pass **several configs** so that the record is excluded (or included) when **any** config matches. Each config is an AND-clause; configs are combined with OR.

**Syntax**: use an **indexed array of associative arrays** (list of pattern sets):

```php
#[Anonymize(
    excludePatterns: [
        // Config 1: exclude when role=admin AND email ends with @nowo.tech
        ['role' => 'admin', 'email' => '%@nowo.tech'],
        // Config 2: exclude when status=deleted
        ['status' => 'deleted'],
        // Config 3: exclude when id <= 100
        ['id' => '<=100'],
    ]
)]
```

- **Within each config**: all fields must match (AND).
- **Between configs**: if any config matches, the record is excluded (OR).

Same for `includePatterns`: include when (config1) OR (config2) OR …

### Relationship Patterns

Patterns can reference fields from related entities using dot notation:

```php
#[Anonymize(includePatterns: ['type.name' => '%HR'])]
class Order
{
    #[ORM\ManyToOne]
    private ?Type $type = null;
}
```

The bundle automatically:
- Detects relationship patterns (fields containing `.`)
- Builds SQL queries with `LEFT JOIN` clauses
- Accesses related entity fields for pattern matching

**Supported relationship types:**
- `ManyToOne` (most common)
- `OneToOne`
- `OneToMany` (via inverse side)

**Limitations:**
- Only direct relationships are supported (one level: `type.name`)
- Nested relationships (e.g., `order.customer.address.city`) may work but are not fully tested
- The association must exist in Doctrine metadata

See [USAGE.md](USAGE.md) for detailed examples and use cases.

## Event System

The bundle provides a comprehensive event system for extensibility. You can listen to events to customize the anonymization process.

### Available Events

Since 1.6 every event can be read without Doctrine types (REQ-ARCH-001 rule 3). The Doctrine getters and the
constructors that take Doctrine objects are deprecated and removed in 2.0; in tests, build events with the static
`create()` factories. The entity manager behind the deprecated getters is not stored on the event object, so dumping
an event does not reveal the connection parameters.

#### BeforeAnonymizeEvent

Dispatched once before anonymization starts, before any entities are processed.

**Properties**:
- `getEntityClasses()`: Returns array of entity class names to be anonymized
- `getEntityManagerName()`: Returns the Doctrine entity manager (connection) name of the run (since 1.6)
- `getEntityManager()`: **Deprecated since 1.6** (removed in 2.0), use `getEntityManagerName()` or inject your own connection
- `setEntityClasses(array $entityClasses)`: Modify which entities will be processed
- `isDryRun()`: Returns whether this is a dry run

#### AfterAnonymizeEvent

Dispatched once after anonymization completes, after all entities have been processed.

**Properties**:
- `getEntityClasses()`: Returns array of entity class names that were anonymized
- `getEntityManagerName()`: Returns the Doctrine entity manager (connection) name of the run (since 1.6)
- `getEntityManager()`: **Deprecated since 1.6** (removed in 2.0)
- `getTotalProcessed()`: Returns total number of records processed
- `getTotalUpdated()`: Returns total number of records updated
- `isDryRun()`: Returns whether this was a dry run

#### BeforeEntityAnonymizeEvent

Dispatched once per entity class before processing its records: after the rows are counted and before the first one
is read (also when the table is empty, with `getTotalRecords()` 0). Informational: it has no skip flag, so it cannot
leave the class out (use the patterns or remove `#[Anonymize]`). Dispatched since 1.4.1 (it was documented but never
dispatched before).

Do not leave a transaction open in this listener (or in `AnonymizePropertyEvent` listeners and entity anonymizer
services): since 1.4.1 the run fails with a `RuntimeException` when the connection's transaction nesting level changed,
because the per-chunk commits would only be nested and nothing would be written.

**Properties**:
- `getEntityClass()`: Returns the entity class name
- `getTableName()`: Returns the table name (since 1.6)
- `getTarget()`: Returns the ORM-free `AnonymizeTarget` (class, table, key columns, field => column map; since 1.6)
- `getEntityManager()`, `getMetadata()`, `getReflection()`: **Deprecated since 1.6** (removed in 2.0)
- `getTotalRecords()`: Returns total number of records for this entity
- `isDryRun()`: Returns whether this is a dry run

#### AfterEntityAnonymizeEvent

Dispatched once per entity class after processing its records.

**Properties**:
- `getEntityClass()`: Returns the entity class name
- `getTableName()`: Returns the table name (since 1.6)
- `getTarget()`: Returns the ORM-free `AnonymizeTarget` (since 1.6)
- `getEntityManager()`, `getMetadata()`, `getReflection()`: **Deprecated since 1.6** (removed in 2.0)
- `getProcessed()`: Returns number of records processed
- `getUpdated()`: Returns number of records updated
- `getPropertyStats()`: Returns statistics per property (property name => count)
- `isDryRun()`: Returns whether this was a dry run

#### AnonymizePropertyEvent

Dispatched before anonymizing each property, allowing listeners to modify the anonymized value or skip anonymization.

**Properties**:
- `getEntityClass()`, `getTableName()`, `getTarget()`: The class, the table and the ORM-free `AnonymizeTarget` (since 1.6)
- `getPropertyName()`: Returns the property name
- `getFieldName()`: Returns the mapped field name, `embed.field` for an embedded value object (since 1.6)
- `getEntityManager()`, `getMetadata()`, `getProperty()`: **Deprecated since 1.6** (removed in 2.0)
- `getColumnName()`: Returns the database column name
- `getOriginalValue()`: Returns the original value before anonymization
- `getAnonymizedValue()`: Returns the anonymized value
- `setAnonymizedValue(mixed $value)`: Modify the anonymized value
- `shouldSkipAnonymization()`: Returns whether anonymization should be skipped
- `setSkipAnonymization(bool $skip)`: Skip anonymization for this property
- `getRecord()`: Returns the full database record
- `isDryRun()`: Returns whether this is a dry run

### Example: Event Listener

```php
// src/EventListener/AnonymizeListener.php
namespace App\EventListener;

use Nowo\AnonymizeBundle\Event\AnonymizePropertyEvent;
use Symfony\Component\EventDispatcher\Attribute\AsEventListener;

#[AsEventListener(event: AnonymizePropertyEvent::class)]
class AnonymizeListener
{
    public function onAnonymizeProperty(AnonymizePropertyEvent $event): void
    {
        // Modify the anonymized value
        if ($event->getPropertyName() === 'email') {
            $event->setAnonymizedValue('custom@example.com');
        }

        // Or skip anonymization for specific conditions
        if ($event->getRecord()['status'] === 'inactive') {
            $event->setSkipAnonymization(true);
        }
    }
}
```

### Example: Event Subscriber

```php
// src/EventSubscriber/AnonymizeSubscriber.php
namespace App\EventSubscriber;

use Nowo\AnonymizeBundle\Event\AfterAnonymizeEvent;
use Nowo\AnonymizeBundle\Event\BeforeAnonymizeEvent;
use Symfony\Component\EventDispatcher\EventSubscriberInterface;

class AnonymizeSubscriber implements EventSubscriberInterface
{
    public static function getSubscribedEvents(): array
    {
        return [
            BeforeAnonymizeEvent::class => 'onBeforeAnonymize',
            AfterAnonymizeEvent::class => 'onAfterAnonymize',
        ];
    }

    public function onBeforeAnonymize(BeforeAnonymizeEvent $event): void
    {
        // Log or modify entity classes before anonymization
        $entityClasses = $event->getEntityClasses();
        // ...
    }

    public function onAfterAnonymize(AfterAnonymizeEvent $event): void
    {
        // Log statistics or perform cleanup after anonymization
        $totalProcessed = $event->getTotalProcessed();
        $totalUpdated = $event->getTotalUpdated();
        // ...
    }
}
```

## Available Faker Types

The bundle supports 40 different faker types with various configuration options. See [FAKERS.md](FAKERS.md) for the complete list with detailed descriptions and configuration options for each faker type.
