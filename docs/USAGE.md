# Usage Guide

This guide covers how to use the Anonymize Bundle in your Symfony application.

> 📋 **Requirements**: This bundle requires **Symfony 6.4 or higher** (Symfony 6.0–6.3 are not supported). See [INSTALLATION.md](INSTALLATION.md) for complete requirements.

## Table of contents

- [Basic Setup](#basic-setup)
  - [Using FakerType Enum (Recommended)](#using-fakertype-enum-recommended)
  - [Doctrine embeds (`#[ORM\Embedded]`)](#doctrine-embeds-ormembedded)
  - [Using Strings (Still Supported)](#using-strings-still-supported)
- [Advanced Usage](#advanced-usage)
  - [Pattern-based Filtering](#pattern-based-filtering)
  - [Truncating Tables (Emptying Before Anonymization)](#truncating-tables-emptying-before-anonymization)
  - [Anonymizing via a custom service (anonymizeService)](#anonymizing-via-a-custom-service-anonymizeservice)
  - [Weight-based Ordering](#weight-based-ordering)
  - [Relationship Patterns](#relationship-patterns)
  - [Custom Service Faker](#custom-service-faker)
  - [Multiple Connections](#multiple-connections)
  - [Limiting to specific entities](#limiting-to-specific-entities)
  - [Anonymization Tracking](#anonymization-tracking)
- [Pattern Matching](#pattern-matching)
- [Specialized Fakers](#specialized-fakers)
  - [Name Fallback Faker](#name-fallback-faker)
  - [DNI/CIF/NIF Faker](#dnicifnif-faker)
  - [HTML Faker](#html-faker)
  - [Nullable Option](#nullable-option)
  - [Custom service resolution](#custom-service-resolution)
  - [Preserve Null Option](#preserve-null-option)
  - [Pattern-Based Faker](#pattern-based-faker)
  - [UTM Faker](#utm-faker)
  - [Copy Faker](#copy-faker)
- [Using it from a DDD / hexagonal application](#using-it-from-a-ddd--hexagonal-application)
  - [Two ways to select what is anonymized](#two-ways-to-select-what-is-anonymized)
  - [What it touches](#what-it-touches)
  - [Keeping domain logic out of the attributes](#keeping-domain-logic-out-of-the-attributes)
  - [Known limitations](#known-limitations)
- [Event System](#event-system)
- [Forms in Twig (REQ-TWIG-005)](#forms-in-twig-req-twig-005)

## Basic Setup

### Using FakerType Enum (Recommended)

For better type safety and IDE autocompletion, you can use the `FakerType` enum instead of strings:

```php
<?php

namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;
use Nowo\AnonymizeBundle\Attribute\Anonymize;
use Nowo\AnonymizeBundle\Attribute\AnonymizeProperty;
use Nowo\AnonymizeBundle\Enum\FakerType;

#[ORM\Entity]
#[Anonymize]  // Entity-level attribute - marks this entity for anonymization
class User
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 255)]
    #[AnonymizeProperty(type: FakerType::EMAIL, weight: 1)]
    private ?string $email = null;

    #[ORM\Column(length: 255)]
    #[AnonymizeProperty(type: FakerType::NAME, weight: 2)]
    private ?string $firstName = null;

    #[ORM\Column(length: 255)]
    #[AnonymizeProperty(type: FakerType::SURNAME, weight: 3)]
    private ?string $lastName = null;

    #[ORM\Column]
    #[AnonymizeProperty(type: FakerType::AGE, weight: 4, options: ['min' => 18, 'max' => 100])]
    private ?int $age = null;

    #[ORM\Column(length: 20, nullable: true)]
    #[AnonymizeProperty(type: FakerType::PHONE, weight: 5)]
    private ?string $phone = null;

    #[ORM\Column(type: Types::STRING, length: 30, nullable: true)]
    #[AnonymizeProperty(
        type: FakerType::DNI_CIF,
        weight: 6,
        options: [
            'type' => 'dni',
            'preserve_null' => true,
        ]
    )]
    private ?string $legalId = null;
}
```

**Benefits of using FakerType enum:**
- ✅ Type safety: IDE autocompletion and type checking
- ✅ No typos: Compile-time validation
- ✅ Better refactoring: IDE can find all usages
- ✅ Self-documenting: All available types in one place

**Backward compatibility:** Strings still work, so existing code doesn't need to change.

### Doctrine embeds (`#[ORM\Embedded]`)

Put `#[AnonymizeProperty]` on the **embeddable** fields (not on the host embed property). The bundle discovers them and maps Doctrine paths such as `phoneNumber.number` to the flattened column (`phone_number` when `columnPrefix: 'phone_'`).

```php
use Doctrine\ORM\Mapping as ORM;
use Nowo\AnonymizeBundle\Attribute\{Anonymize, AnonymizeProperty};
use Nowo\AnonymizeBundle\Enum\FakerType;

#[ORM\Embeddable]
class PhoneNumber
{
    #[ORM\Column(name: 'number', length: 255, nullable: true)]
    #[AnonymizeProperty(type: FakerType::PHONE, weight: 1, options: ['preserve_null' => true])]
    private ?string $number = null;

    #[ORM\Column(name: 'verification_code', length: 6, nullable: true)]
    #[AnonymizeProperty(type: FakerType::NULL, weight: 2)]
    private ?string $verificationCode = null;
}

#[ORM\Entity]
#[Anonymize] // still required on the host entity
class User
{
    #[ORM\Embedded(class: PhoneNumber::class, columnPrefix: 'phone_')]
    private PhoneNumber $phoneNumber;
}
```

Notes:
- The host entity still needs `#[Anonymize]`.
- `#[AnonymizeProperty]` on the embed **association** itself (`$phoneNumber`) is ignored; only nested scalar fields are processed.
- `nowo:anonymize:info` / stats show the Doctrine path (`phoneNumber.number`).

### Using Strings (Still Supported)

You can still use strings if you prefer:

```php
#[ORM\Column(length: 255)]
#[AnonymizeProperty(type: 'email', weight: 1)]
private ?string $email = null;

#[ORM\Column(type: Types::STRING, length: 30, nullable: true)]
#[AnonymizeProperty(
    type: 'dni_cif',
    weight: 4,
    options: [
        'type' => 'dni',
        'preserve_null' => true,
    ]
)]
private ?string $legalId = null;
```

2. **Run the anonymization command**:

```bash
php bin/console nowo:anonymize:run
```

## Advanced Usage

### Pattern-based Filtering

The bundle supports **two levels of pattern matching** that work together:

1. **Entity-level patterns** (`#[Anonymize]`): Determine if a **record** is a candidate for anonymization
2. **Property-level patterns** (`#[AnonymizeProperty]`): Determine if a **property** should be anonymized (only when the record is already a candidate)

#### How Pattern Combination Works

The anonymization process follows this logic:

1. **First**: Check if the record matches entity-level patterns
   - If **NO** → Skip the entire record (nothing is anonymized)
   - If **YES** → Continue to step 2

2. **Then**: For each property with `#[AnonymizeProperty]`, check if it matches property-level patterns
   - If **YES** → Anonymize the property
   - If **NO** → Skip the property (leave it unchanged)

**Important**: A property is only anonymized when **BOTH** conditions are met:
- The record matches entity-level patterns (if defined)
- The property matches its own patterns (if defined)

#### Examples

**Example 1: Entity-level filtering only**

```php
#[ORM\Entity]
#[Anonymize(
    includePatterns: ['status' => 'active'],
    excludePatterns: ['id' => '<=100']
)]
class User
{
    #[ORM\Column(length: 255)]
    #[AnonymizeProperty(type: 'email')]  // No property-level patterns
    private ?string $email = null;
    
    #[ORM\Column(length: 255)]
    #[AnonymizeProperty(type: 'name')]   // No property-level patterns
    private ?string $firstName = null;
}
```

**Result**:
- Records with `status='active'` AND `id>100` → **Both** `email` and `firstName` are anonymized
- Records with `status!='active'` OR `id<=100` → **Nothing** is anonymized (entire record skipped)

**Example 2: Property-level filtering only**

```php
#[ORM\Entity]
#[Anonymize]  // No entity-level patterns (all records are candidates)
class User
{
    #[ORM\Column(length: 255)]
    #[AnonymizeProperty(
        type: 'email',
        includePatterns: ['role' => 'admin']  // Only admins
    )]
    private ?string $email = null;
    
    #[ORM\Column(length: 255)]
    #[AnonymizeProperty(
        type: 'name',
        includePatterns: ['status' => 'active']  // Only active users
    )]
    private ?string $firstName = null;
}
```

**Result**:
- All records are candidates (no entity-level filter)
- Records with `role='admin'` → `email` is anonymized, `firstName` depends on `status`
- Records with `status='active'` → `firstName` is anonymized, `email` depends on `role`
- Records with `role='admin'` AND `status='active'` → **Both** are anonymized

**Example 3: Combined entity and property patterns**

```php
#[ORM\Entity]
#[Anonymize(
    includePatterns: ['status' => 'active'],  // Only active users
    excludePatterns: ['id' => '<=100']        // Exclude first 100 records
)]
class User
{
    #[ORM\Column(length: 255)]
    #[AnonymizeProperty(
        type: 'email',
        includePatterns: ['role' => 'admin']  // Only admins
    )]
    private ?string $email = null;
    
    #[ORM\Column(length: 255)]
    #[AnonymizeProperty(
        type: 'name',
        includePatterns: ['department' => 'IT']  // Only IT department
    )]
    private ?string $firstName = null;
}
```

**Example 4: Array value (OR within one field)**

```php
#[AnonymizeProperty(
    type: 'email',
    excludePatterns: ['email' => ['%@nowo.tech', 'operador@example.com']]  // Exclude when email matches any option
)]
private ?string $email = null;
```

**Example 5: Multiple configs (OR between configs)**

```php
#[Anonymize(
    excludePatterns: [
        ['role' => 'admin', 'email' => '%@nowo.tech'],  // Config 1: exclude when both match
        ['status' => 'deleted'],                         // Config 2: exclude when status=deleted
        ['id' => '<=100'],                               // Config 3: exclude first 100 records
    ]
)]
class User { ... }
```

**Result** (all conditions must be met):

| Record Conditions | Entity Match? | email Anonymized? | firstName Anonymized? |
|------------------|---------------|-------------------|----------------------|
| `status='active'`, `id>100`, `role='admin'`, `department='IT'` | ✅ YES | ✅ YES | ✅ YES |
| `status='active'`, `id>100`, `role='admin'`, `department='Sales'` | ✅ YES | ✅ YES | ❌ NO |
| `status='active'`, `id>100`, `role='user'`, `department='IT'` | ✅ YES | ❌ NO | ✅ YES |
| `status='active'`, `id>100`, `role='user'`, `department='Sales'` | ✅ YES | ❌ NO | ❌ NO |
| `status='inactive'`, `id>100`, `role='admin'`, `department='IT'` | ❌ NO | ❌ NO | ❌ NO |
| `status='active'`, `id=50`, `role='admin'`, `department='IT'` | ❌ NO | ❌ NO | ❌ NO |

**Example 4: Complex scenario with OR operator**

```php
#[ORM\Entity]
#[Anonymize(
    includePatterns: ['status' => 'inactive|unsubscribed']  // Multiple statuses
)]
class EmailSubscription
{
    #[ORM\Column(length: 255)]
    #[AnonymizeProperty(
        type: 'email',
        includePatterns: ['email' => '%@test-domain.com|%@example.com']  // Multiple domains
    )]
    private ?string $email = null;
    
    #[ORM\Column(length: 255, nullable: true)]
    #[AnonymizeProperty(
        type: 'email',
        includePatterns: ['status' => 'unsubscribed']  // Only if unsubscribed
    )]
    private ?string $backupEmail = null;
}
```

**Result**:
- Records with `status='inactive'` OR `status='unsubscribed'` → Entity-level match
  - If `email` contains `@test-domain.com` OR `@example.com` → `email` is anonymized
  - If `status='unsubscribed'` → `backupEmail` is anonymized
  - If `status='inactive'` → `backupEmail` is NOT anonymized (doesn't match property pattern)

#### Pattern Matching Rules Summary

1. **Entity-level patterns** (`#[Anonymize]`):
   - If **empty** → All records are candidates
   - If **defined** → Only matching records are candidates
   - **Exclusions take precedence** over inclusions

2. **Property-level patterns** (`#[AnonymizeProperty]`):
   - If **empty** → Property is anonymized (when record is candidate)
   - If **defined** → Property is anonymized only when patterns match
   - **Exclusions take precedence** over inclusions

3. **Combination logic**:
   - Record must match entity patterns **AND** property must match its patterns
   - If entity patterns don't match → **Nothing** is anonymized
   - If entity patterns match but property patterns don't → **Only that property** is skipped

#### Common Use Cases

**Use Case 1: Anonymize all properties for specific records**
```php
#[Anonymize(includePatterns: ['status' => 'archived'])]
class User
{
    #[AnonymizeProperty(type: 'email')]    // No patterns = always anonymized when record matches
    #[AnonymizeProperty(type: 'name')]      // No patterns = always anonymized when record matches
}
```

**Use Case 2: Anonymize specific properties for all records**
```php
#[Anonymize]  // No patterns = all records are candidates
class User
{
    #[AnonymizeProperty(type: 'email', includePatterns: ['role' => 'admin'])]  // Only admins
    #[AnonymizeProperty(type: 'name')]  // All users
}
```

**Use Case 3: Conditional anonymization based on multiple criteria**
```php
#[Anonymize(includePatterns: ['status' => 'inactive|archived'])]
class User
{
    #[AnonymizeProperty(type: 'email', includePatterns: ['email' => '%@old-domain.com'])]  // Old domain emails
    #[AnonymizeProperty(type: 'phone', includePatterns: ['country' => 'US|CA'])]  // US/Canada phones
}
```

### Truncating Tables (Emptying Before Anonymization)

You can configure entities to have their tables **emptied (truncated) before anonymization**. This is useful for:
- Temporary data tables
- Cache tables
- Log tables
- Tables that should be completely cleared

**Important**: Table truncation is executed **BEFORE** any anonymization, regardless of entity processing order.

#### Basic Usage

```php
#[ORM\Entity]
#[Anonymize(truncate: true)]  // Table will be emptied before anonymization
class TempData
{
    #[AnonymizeProperty(type: FakerType::EMAIL, weight: 1)]
    private ?string $email = null;
}
```

#### Ordering Truncation

When you have multiple tables with dependencies, you can control the truncation order using `truncate_order`:

```php
#[ORM\Entity]
#[Anonymize(
    truncate: true,
    truncate_order: 1  // Lower numbers = earlier execution
)]
class TempData
{
    // This table will be truncated first
}

#[ORM\Entity]
#[Anonymize(
    truncate: true,
    truncate_order: 2  // This table will be truncated second
)]
class CacheData
{
    // This table will be truncated after TempData
}

#[ORM\Entity]
#[Anonymize(
    truncate: true,
    truncate_order: null  // No explicit order - truncated alphabetically after explicit orders
)]
class LogEntry
{
    // This table will be truncated last (alphabetically)
}
```

**Ordering Rules**:
1. Tables with explicit `truncate_order` are truncated first (lower numbers = earlier)
2. Tables without `truncate_order` (null) are truncated last, in alphabetical order
3. If multiple tables have the same `truncate_order`, they are truncated alphabetically

#### Database Support

The bundle handles foreign key constraints automatically:
- **MySQL**: Temporarily disables foreign key checks
- **PostgreSQL**: Uses `TRUNCATE TABLE ... CASCADE` to handle dependencies
- **SQLite**: Temporarily disables foreign key checks and resets auto-increment

#### Polymorphic entities (STI/CTI)

When an entity uses **Doctrine Single Table Inheritance (STI)** or **Class Table Inheritance (CTI)** (discriminator column), truncation and anonymization are **scoped to that entity's discriminator value**:

- **Truncation**: With `truncate: true`, the bundle runs `DELETE FROM table WHERE discriminator_column = value` instead of truncating the whole table. Other subtypes in the same table are left untouched.
- **Anonymization**: When loading records, only rows matching this entity's discriminator are selected and updated.

No extra configuration is required; the bundle detects inheritance from Doctrine metadata. Example:

```php
#[ORM\Entity]
#[ORM\InheritanceType('SINGLE_TABLE')]
#[ORM\DiscriminatorColumn(name: 'type', type: 'string')]
#[ORM\DiscriminatorMap(['email' => EmailNotification::class, 'sms' => SmsNotification::class])]
#[Anonymize(truncate: true, truncate_order: 1)]
abstract class AbstractNotification { /* ... */ }

#[ORM\DiscriminatorValue('sms')]
class SmsNotification extends AbstractNotification { /* ... */ }  // Only SMS rows are truncated/anon.
```

#### Example: Complete Truncation Scenario

```php
// Step 1: Truncate dependent tables first
#[ORM\Entity]
#[Anonymize(truncate: true, truncate_order: 1)]
class OrderItem
{
    // Truncated first (order 1)
}

// Step 2: Truncate parent tables
#[ORM\Entity]
#[Anonymize(truncate: true, truncate_order: 2)]
class Order
{
    // Truncated second (order 2)
}

// Step 3: Truncate other tables alphabetically
#[ORM\Entity]
#[Anonymize(truncate: true, truncate_order: null)]
class LogEntry
{
    // Truncated last (alphabetically)
}
```

**Execution Order**:
1. `OrderItem` (order: 1)
2. `Order` (order: 2)
3. `LogEntry` (order: null, alphabetical)

#### Demo Fixtures

The bundle includes demo fixtures for testing truncation functionality:

- **TempDataFixtures**: 8 records of temporary data with emails, names, and phones
- **CacheDataFixtures**: 6 records of cache data with complex JSON structures
- **LogEntryFixtures**: 10 records of log entries with messages, IP addresses, and timestamps

These fixtures are available in all demo projects (Symfony 7 and 8) and can be loaded using:
```bash
php bin/console doctrine:fixtures:load
```

### Anonymizing via a custom service (anonymizeService)

For some entities you may want to **delegate anonymization to a service** instead of using `AnonymizeProperty` attributes (e.g. polymorphic subtypes with different logic, external APIs, or complex rules). Use the `anonymizeService` option on `#[Anonymize]`:

1. Implement `Nowo\AnonymizeBundle\Service\RowAnonymizerInterface` (since 1.6; `EntityAnonymizerServiceInterface`, which takes the entity manager and the class metadata, is deprecated and removed in 2.0). The interface has three methods:

   - **`supportsBatch(): bool`** — Return `true` if the service can anonymize a chunk of records in one go (then the bundle will call `anonymizeRows()` per chunk); return `false` to work record-by-record (then the bundle will call `anonymizeRow()` for each record).
   - **`anonymizeRow(AnonymizeTarget $target, array $record, bool $dryRun): array`** — Anonymize a single record; return a map `column => new value` for columns to update.
   - **`anonymizeRows(AnonymizeTarget $target, array $records, bool $dryRun): array`** — When `supportsBatch()` is true, the bundle calls this once per chunk with all records in the chunk; return a map `record index => (column => new value)`.

   `AnonymizeTarget` names the class, the table, the primary-key columns and the field => column map, so no Doctrine type is needed.

```php
namespace App\Service;

use Nowo\AnonymizeBundle\Metadata\AnonymizeTarget;
use Nowo\AnonymizeBundle\Service\RowAnonymizerInterface;

class SmsNotificationAnonymizerService implements RowAnonymizerInterface
{
    public function supportsBatch(): bool
    {
        return false; // record-by-record
    }

    public function anonymizeRow(AnonymizeTarget $target, array $record, bool $dryRun): array
    {
        return [
            'recipient' => '+34' . random_int(600000000, 699999999),
            'message'   => 'Anonymized message ' . ($record['id'] ?? ''),
        ];
    }

    public function anonymizeRows(AnonymizeTarget $target, array $records, bool $dryRun): array
    {
        $result = [];
        foreach ($records as $index => $record) {
            $result[$index] = $this->anonymizeRow($target, $record, $dryRun);
        }
        return $result;
    }
}
```

2. Register the service and reference it in the entity:

```php
#[ORM\Entity]
#[ORM\DiscriminatorValue('sms')]
#[Anonymize(anonymizeService: SmsNotificationAnonymizerService::class)]
class SmsNotification extends AbstractNotification
{
    // No AnonymizeProperty needed; the service handles all updates
}
```

- When `anonymizeService` is set, **you do not need any `#[AnonymizeProperty]`** on that entity; the command will process it and call the service for each record (or per chunk when `supportsBatch()` is true). Property-level attributes, if present, are ignored; the service's return value is the only source of updates.
- **Record-by-record vs batch**: If `supportsBatch()` returns `false`, the bundle calls `anonymizeRow($record)` for each record. If it returns `true`, it calls `anonymizeRows($records)` once per chunk (of size `batch_size`), so the service can optimize bulk work (e.g. one API call for many records).
- Entity-level `includePatterns` / `excludePatterns` still apply: record by record, excluded records are skipped and the service is not called; by batch, the service receives the whole chunk and the bundle drops the updates of excluded records.
- The bundle resolves the service by id (FQCN or alias) from its **plugin locator** — a service locator built at compile time with every service implementing `RowAnonymizerInterface` or the deprecated `EntityAnonymizerServiceInterface` (or tagged `nowo_anonymize.entity_anonymizer`). A service implementing both is called through `RowAnonymizerInterface`. The service **does not need to be public** (since the release after 1.2.4; older releases required `public: true`). See the demo: `SmsNotification` and `App\Service\SmsNotificationAnonymizerService` in `demo/symfony8`.

**Example: polymorphic entity and migrating file paths (e.g. AWS S3)**  
If your entity stores **file paths** (e.g. S3 keys) and anonymization should **copy the file from one bucket to another** and update the path in the DB, use a custom service that reads the path from the record, performs the copy (or uploads a placeholder), and returns the new path. See [EXAMPLES_POLYMORPHISM_ANONYMIZE_SERVICE.md](EXAMPLES_POLYMORPHISM_ANONYMIZE_SERVICE.md) for a full step-by-step example (polymorphism + service + flow).

### Weight-based Ordering

Properties with lower weights are anonymized first. Properties without weights are processed last, alphabetically:

```php
#[AnonymizeProperty(type: 'email', weight: 1)]      // Processed first
#[AnonymizeProperty(type: 'name', weight: 2)]       // Processed second
#[AnonymizeProperty(type: 'phone')]                 // Processed last (no weight)
```

### Relationship Patterns

You can use patterns that reference related entities using dot notation (e.g., `type.name`, `category.code`):

```php
#[ORM\Entity]
#[Anonymize(
    // Anonymize orders where the related Type entity's name contains 'HR'
    includePatterns: ['type.name' => '%HR', 'status' => 'completed']
)]
class Order
{
    #[ORM\ManyToOne]
    private ?Type $type = null;
    
    #[ORM\Column(length: 50)]
    private ?string $status = null;
    
    #[AnonymizeProperty(type: 'email')]
    private ?string $customerEmail = null;
}
```

**How it works:**
- The bundle automatically detects relationship patterns (fields with dots)
- It builds SQL queries with `LEFT JOIN` clauses to access related entity fields
- Patterns work with all comparison operators and SQL LIKE patterns
- Multiple relationship levels are supported (e.g., `order.customer.address.city`)

**Example with multiple relationships:**
```php
#[Anonymize(includePatterns: [
    'type.name' => '%HR',           // Type name contains 'HR'
    'customer.status' => 'active',   // Customer is active
    'status' => 'completed'          // Order is completed
])]
class Order
{
    #[ORM\ManyToOne]
    private ?Type $type = null;
    
    #[ORM\ManyToOne]
    private ?Customer $customer = null;
    
    #[ORM\Column(length: 50)]
    private ?string $status = null;
}
```

**Note:** Relationship patterns require that the association exists in Doctrine metadata. The bundle will skip patterns for non-existent associations.

### Custom Service Faker

You can create custom faker services by implementing `FakerInterface`. The bundle includes a comprehensive example faker that demonstrates best practices.

#### Example Custom Faker

The bundle provides `ExampleCustomFaker` as a reference implementation located at:
```
src/Faker/Example/ExampleCustomFaker.php
```

This example demonstrates:
- How to preserve the original value (useful for testing events)
- How to access other fields from the current record
- How to access related entities using EntityManager
- How to implement custom anonymization logic

**To use it as a reference:**
1. Copy `src/Faker/Example/ExampleCustomFaker.php` to your project (e.g., `src/Service/YourCustomFaker.php`)
2. Change the namespace to match your project (e.g., `App\Service`)
3. Update the class name if needed
4. Implement your custom logic in the `generate()` method
5. Register it as a service (autowiring is enough). Services implementing `FakerInterface` are resolvable by id whatever their visibility; a duck-typed service (only a `generate()` method or `__invoke()`) must be public or tagged `nowo_anonymize.faker` — see [Custom service resolution](#custom-service-resolution)
6. Use it in your entity:

```php
use Nowo\AnonymizeBundle\Attribute\AnonymizeProperty;

#[AnonymizeProperty(
    type: 'service',
    service: 'App\Service\YourCustomFaker',
    weight: 1,
    options: [
        'preserve_original' => false,  // Set to true to preserve original value
        'custom_option' => 'value'
    ]
)]
#[ORM\Column(type: Types::STRING, length: 255)]
private ?string $customField = null;
```

**Accessing Data:**

The `$options` array in `generate()` contains:
- `original_value` (mixed): The original value of the field being anonymized (always provided)
- `record` (array): The full database record with all fields of the current entity (always provided)
- Any custom options passed via the `options` parameter in `#[AnonymizeProperty]`

**Example: Accessing other fields from the record**

```php
public function generate(array $options = []): mixed
{
    $originalValue = $options['original_value'] ?? null;
    $record = $options['record'] ?? [];
    
    // Access other fields from the current entity
    $otherField = $record['other_field'] ?? null;
    $relatedId = $record['related_entity_id'] ?? null;
    
    // Your custom anonymization logic
    return 'anonymized_value';
}
```

**Example: Accessing related entities**

```php
use Doctrine\ORM\EntityManagerInterface;
use Nowo\AnonymizeBundle\Faker\FakerInterface;
use Symfony\Component\DependencyInjection\Attribute\Autoconfigure;

#[Autoconfigure(public: true)]
class CustomFaker implements FakerInterface
{
    public function __construct(
        private EntityManagerInterface $entityManager
    ) {}
    
    public function generate(array $options = []): mixed
    {
        $record = $options['record'] ?? [];
        $relatedId = $record['related_entity_id'] ?? null;
        
        if ($relatedId) {
            $relatedEntity = $this->entityManager
                ->getRepository(RelatedEntity::class)
                ->find($relatedId);
            
            // Use related entity data in your anonymization logic
        }
        
        return 'anonymized_value';
    }
}
```

**Events:**

The bundle dispatches events that you can listen to for advanced customization:

- **AnonymizePropertyEvent**: Dispatched before anonymizing each property
  - Access via: `$event->getOriginalValue()`, `$event->getRecord()`, `$event->getTableName()`, `$event->getPropertyName()`, `$event->getColumnName()`
  - Modify via: `$event->setAnonymizedValue($newValue)`
  - Skip via: `$event->setSkipAnonymization(true)`

- **BeforeAnonymizeEvent**: Dispatched before starting anonymization
- **AfterAnonymizeEvent**: Dispatched after completing anonymization
- **BeforeEntityAnonymizeEvent**: Dispatched once per entity class, after counting its rows and before reading any of them (`getTotalRecords()`, `isDryRun()`); informational, it cannot skip the class
- **AfterEntityAnonymizeEvent**: Dispatched after anonymizing an entity class

**Example Event Listener:**

```php
use Nowo\AnonymizeBundle\Event\AnonymizePropertyEvent;
use Symfony\Component\EventDispatcher\Attribute\AsEventListener;

#[AsEventListener(event: AnonymizePropertyEvent::class)]
class CustomAnonymizeListener
{
    public function onAnonymizeProperty(AnonymizePropertyEvent $event): void
    {
        // Access original value
        $originalValue = $event->getOriginalValue();
        
        // Access full record
        $record = $event->getRecord();
        
        // Table and column of the value (since 1.6; no Doctrine type needed)
        $table  = $event->getTableName();
        $column = $event->getColumnName();
        
        // Modify the anonymized value
        $event->setAnonymizedValue('custom_value');
        
        // Or skip anonymization
        // $event->setSkipAnonymization(true);
    }
}
```

**Basic Custom Faker Implementation:**

If you don't need the advanced features, you can create a simple custom faker:

```php
use Nowo\AnonymizeBundle\Faker\FakerInterface;
use Symfony\Component\DependencyInjection\Attribute\Autoconfigure;

#[Autoconfigure(public: true)]
class CustomFaker implements FakerInterface
{
    public function generate(array $options = []): mixed
    {
        // Your custom anonymization logic
        $originalValue = $options['original_value'] ?? null;
        $record = $options['record'] ?? [];
        
        // Return anonymized value
        return 'anonymized_value';
    }
}
```

The service must implement `FakerInterface` or have a `generate()` method.

### Multiple Connections

The bundle automatically processes all Doctrine connections. You can also specify specific connections:

```bash
php bin/console nowo:anonymize:run --connection default --connection secondary
```

### Limiting to specific entities

To run anonymization for only one or a few entities (e.g. to test an entity’s `anonymizeService` or event listeners), use `--entity` with the full entity class name. You can pass it multiple times:

```bash
# Single entity (e.g. to test SmsNotificationAnonymizerService)
php bin/console nowo:anonymize:run --entity "App\Entity\SmsNotification" --dry-run

# Multiple entities
php bin/console nowo:anonymize:run --entity "App\Entity\User" --entity "App\Entity\Customer"
```

See [COMMANDS.md](COMMANDS.md) for all options.

### Anonymization Tracking

Track which records have been anonymized using the `AnonymizableTrait`:

```php
use Nowo\AnonymizeBundle\Trait\AnonymizableTrait;

#[ORM\Entity]
#[Anonymize]
class User
{
    use AnonymizableTrait;
    // ... your properties
}
```

**Generate migration for the `anonymized` column**:

```bash
php bin/console nowo:anonymize:generate-column-migration
```

This command will:
1. Scan all entities using `AnonymizableTrait` (since 1.5 also those configured with `mark_anonymized: true`, see
   [Using it from a DDD / hexagonal application](#using-it-from-a-ddd--hexagonal-application))
2. Check if the `anonymized` column already exists
3. Generate SQL migrations to add the column if missing

**After anonymization**, records are automatically marked with `anonymized = true`. You can query them:

> The flag is written **only** for entity classes that use `AnonymizableTrait` (and whose table has the `anonymized`
> column), and only on the rows the bundle actually updated. An entity that maps its own `anonymized` column another
> way (XML mapping, its own property, no trait) does **not** get the flag in 1.4.x: the column keeps its value. Do not
> set it with a table-wide `UPDATE`, which would also mark rows the run left untouched (excluded by patterns, skipped
> by listeners, other classes sharing the table). Writing the flag whenever the table has the `anonymized` column,
> trait or not, is planned for 1.5.

```sql
SELECT * FROM users WHERE anonymized = true;
```

Or check programmatically:

```php
if ($user->isAnonymized()) {
    // This record has been anonymized
}
```

## Pattern Matching

Patterns support the following operators:

- `>`: Greater than (e.g., `'id' => '>100'`)
- `>=`: Greater than or equal
- `<`: Less than
- `<=`: Less than or equal
- `=`: Equal to
- `!=` or `<>`: Not equal to
- `%`: SQL LIKE pattern (e.g., `'name' => 'John%'`)

## Specialized Fakers

### Name Fallback Faker

The `name_fallback` faker handles cases where an entity has multiple name fields (e.g., `name` and `firstname`) where one can be nullable. It ensures data consistency by generating a random value for the null field when the related field has a value.

**Use Case**: When you have entities with nullable related name fields and want to ensure both fields are populated after anonymization.

**Example**:
```php
#[ORM\Entity]
#[Anonymize]
class Person
{
    #[ORM\Column(length: 255, nullable: true)]
    #[AnonymizeProperty(
        type: 'name_fallback',
        options: ['fallback_field' => 'firstname', 'gender' => 'random']
    )]
    private ?string $name = null;

    #[ORM\Column(length: 255, nullable: true)]
    #[AnonymizeProperty(
        type: 'name_fallback',
        options: ['fallback_field' => 'name', 'gender' => 'random']
    )]
    private ?string $firstname = null;
}
```

**Behavior**:
- If `name = 'John'` and `firstname = null` → generates a random `firstname`
- If `name = null` and `firstname = 'Jane'` → generates a random `name`
- If both are `null` → generates both randomly
- If both have values → anonymizes both normally

**Options**:
- `fallback_field` (required): Name of the related field to check (e.g., `'firstname'` or `'name'`)
- `gender` (optional): `'male'`, `'female'`, or `'random'` (default: `'random'`)
- `locale_specific` (optional): Use locale-specific names (default: `true`)

### DNI/CIF/NIF Faker

The `dni_cif` faker generates anonymized Spanish identification numbers (DNI, CIF, or NIF) with proper format validation.

**Use Case**: Anonymizing Spanish personal or company identification numbers while maintaining the correct format.

**Example**:
```php
#[ORM\Entity]
#[Anonymize]
class Customer
{
    #[ORM\Column(length: 20, nullable: true)]
    #[AnonymizeProperty(
        type: 'dni_cif',
        options: ['type' => 'auto', 'formatted' => false]
    )]
    private ?string $documentId = null;
}
```

**Types**:
- `'dni'`: Generates DNI format (8 digits + 1 letter, e.g., `12345678A`)
- `'cif'`: Generates CIF format (1 letter + 7 digits + 1 letter/digit, e.g., `A12345674`)
- `'nif'`: Same as DNI (8 digits + 1 letter)
- `'auto'`: Auto-detects type from original value if available, otherwise defaults to DNI

**Options**:
- `type` (optional): `'dni'`, `'cif'`, `'nif'`, or `'auto'` (default: `'auto'`)
- `formatted` (optional): Add separators (default: `false`)
  - DNI formatted: `12345678-A`
  - CIF formatted: `A-1234567-4`

**Examples**:
```php
// DNI with formatting
#[AnonymizeProperty(type: 'dni_cif', options: ['type' => 'dni', 'formatted' => true])]

// CIF without formatting
#[AnonymizeProperty(type: 'dni_cif', options: ['type' => 'cif', 'formatted' => false])]

// Auto-detect from original value
#[AnonymizeProperty(type: 'dni_cif', options: ['type' => 'auto'])]
```

### HTML Faker

The `html` faker generates anonymized HTML content with lorem ipsum text. Perfect for anonymizing email signatures, HTML templates, and other HTML content.

**Use Case**: Anonymizing email signatures, HTML email bodies, HTML templates, or any HTML content while maintaining valid HTML structure.

**Example**:
```php
#[ORM\Entity]
#[Anonymize]
class EmailSignature
{
    #[ORM\Column(type: 'text', nullable: true)]
    #[AnonymizeProperty(
        type: 'html',
        options: [
            'type' => 'signature',
            'include_links' => true,
            'include_styles' => false,
        ]
    )]
    private ?string $signature = null;

    #[ORM\Column(type: 'text', nullable: true)]
    #[AnonymizeProperty(
        type: 'html',
        options: [
            'type' => 'paragraph',
            'min_paragraphs' => 1,
            'max_paragraphs' => 3,
            'include_links' => true,
        ]
    )]
    private ?string $emailBody = null;
}
```

**Types**:
- `'signature'`: Generates email signature-like HTML with name, title, company, and contact info (default)
- `'paragraph'`: Generates HTML paragraphs with lorem ipsum
- `'list'`: Generates HTML lists (ul/ol) with lorem ipsum items
- `'mixed'`: Generates mixed HTML content (paragraphs, lists, headings)

**Options**:
- `type` (optional): `'signature'`, `'paragraph'`, `'list'`, or `'mixed'` (default: `'signature'`)
- `include_links` (optional): Include hyperlinks in HTML (default: `true`)
- `include_styles` (optional): Include inline styles (default: `false`)
- `min_paragraphs` (optional): Minimum number of paragraphs (default: `1`)
- `max_paragraphs` (optional): Maximum number of paragraphs (default: `3`)
- `min_list_items` (optional): Minimum number of list items (default: `2`)
- `max_list_items` (optional): Maximum number of list items (default: `5`)

**Examples**:
```php
// Email signature with links
#[AnonymizeProperty(type: 'html', options: ['type' => 'signature', 'include_links' => true])]

// Email signature with styles
#[AnonymizeProperty(type: 'html', options: ['type' => 'signature', 'include_styles' => true])]

// HTML paragraphs
#[AnonymizeProperty(type: 'html', options: ['type' => 'paragraph', 'min_paragraphs' => 2, 'max_paragraphs' => 5])]

// HTML list
#[AnonymizeProperty(type: 'html', options: ['type' => 'list', 'min_list_items' => 3, 'max_list_items' => 7])]

// Mixed HTML content
#[AnonymizeProperty(type: 'html', options: ['type' => 'mixed', 'include_styles' => true])]
```

**Signature Output Example**:
```html
<div>
    <p><strong>John Doe</strong><br>
    Senior Developer<br>
    Tech Solutions Inc.</p>
    <p>Phone: <a href="tel:+34612345678">+34 612 345 678</a><br>
    Email: <a href="mailto:john.doe@example.com">john.doe@example.com</a><br>
    Website: <a href="https://www.example.com">www.example.com</a></p>
</div>
```

### Nullable Option

All fakers support a `nullable` option that allows you to generate `null` values with a configurable probability. This is useful for simulating real-world data where some fields may be optional.

**Options**:
- `nullable` (bool): Enable null value generation (default: `false`)
- `null_probability` (int): Probability of generating null (0-100, default: `0`)
  - `0` = never null (always generates a value)
  - `100` = always null (never generates a value)
  - `30` = 30% chance of being null, 70% chance of generating a value

**Example**:
```php
#[ORM\Entity]
#[Anonymize]
class User
{
    #[ORM\Column(length: 255, nullable: true)]
    #[AnonymizeProperty(
        type: 'email',
        options: [
            'nullable' => true,
            'null_probability' => 20  // 20% chance of being null
        ]
    )]
    private ?string $optionalEmail = null;

    #[ORM\Column(length: 255, nullable: true)]
    #[AnonymizeProperty(
        type: 'phone',
        options: [
            'nullable' => true,
            'null_probability' => 50  // 50% chance of being null
        ]
    )]
    private ?string $phone = null;

    #[ORM\Column(type: 'text', nullable: true)]
    #[AnonymizeProperty(
        type: 'html',
        options: [
            'type' => 'signature',
            'nullable' => true,
            'null_probability' => 10  // 10% chance of being null
        ]
    )]
    private ?string $emailSignature = null;
}
```

**Use Cases**:
- Simulating optional fields in your database
- Testing how your application handles null values
- Creating more realistic anonymized datasets
- Matching the null distribution of your original data

**Note**: The `nullable` option works with all faker types. When a value is determined to be null, it bypasses the faker generation and sets the field to `null` directly.

### Custom service resolution

Custom fakers (`type: 'service'`) and entity anonymizers (`#[Anonymize(anonymizeService: ...)]`) are looked up by service id in a **closed service locator** that the bundle builds at compile time (REQ-DI-001; the bundle no longer receives the whole service container). The locator contains:

| Service | Included | Visibility |
|---------|----------|------------|
| Implements `Nowo\AnonymizeBundle\Faker\FakerInterface` | Always | Public or private |
| Implements `Nowo\AnonymizeBundle\Service\RowAnonymizerInterface` (since 1.6) or the deprecated `EntityAnonymizerServiceInterface` | Always | Public or private |
| Tagged `nowo_anonymize.faker` or `nowo_anonymize.entity_anonymizer` | Always | Public or private |
| Only a public `generate()` / `__invoke()` method (duck typing, **deprecated** since 1.3) | When the service is **public** | Public only |
| Any other service | Never | — |

Aliases of included services (e.g. a custom id pointing to your class) are included too. To use a duck-typed private service, tag it:

```yaml
services:
    App\Anonymizer\LegacyReferenceGenerator:
        tags: ['nowo_anonymize.faker']
```

When an id is not in the locator, the service faker fails with `Service "<id>" not found. Custom faker services must implement ... or be tagged "nowo_anonymize.faker".`

### Preserve Null Option

`nowo:anonymize:run` never anonymizes a column whose original value is `NULL`: NULL values are always left unchanged, so only fields that have values are anonymized. The `preserve_null` option documents that intent on an attribute and is accepted on every faker for compatibility; it has no additional effect.

**Options**:
- `preserve_null` (bool): Documents that NULL originals stay NULL (always the case; default: `false`)

**Example**:
```php
#[ORM\Entity]
#[Anonymize]
class User
{
    #[ORM\Column(length: 255, nullable: true)]
    #[AnonymizeProperty(
        type: 'email',
        options: ['preserve_null' => true]  // Skip if null, anonymize if has value
    )]
    private ?string $optionalEmail = null;

    #[ORM\Column(length: 255, nullable: true)]
    #[AnonymizeProperty(
        type: 'dni_cif',
        options: [
            'type' => 'dni',
            'preserve_null' => true  // Only anonymize if DNI exists
        ]
    )]
    private ?string $legalId = null;
}
```

**Behavior**:
- If original value is `null` and `preserve_null` is `true` → Skip anonymization (field remains null)
- If original value has a value and `preserve_null` is `true` → Anonymize normally
- If `preserve_null` is `false` (default) → Always anonymize, even if original is null

**Use Cases**:
- Anonymizing only fields that have values, preserving nulls
- Maintaining data structure where nulls have meaning
- Selective anonymization based on data presence

**Note**: The `preserve_null` option works with all faker types and takes precedence over `nullable` option. If `preserve_null` is `true` and the original value is null, the field is skipped entirely (not added to updates).

### Pattern-Based Faker

The `pattern_based` faker allows you to construct values based on other fields while preserving patterns from the original value. Perfect for cases where fields are derived from other fields but need to maintain certain patterns.

**Use Case**: When you have fields that are constructed from other fields (e.g., `username` from `email`) but need to preserve patterns from the original value (e.g., a number in parentheses).

**Example**:
```php
#[ORM\Entity]
#[Anonymize]
class User
{
    #[AnonymizeProperty(type: 'email', weight: 1)]
    public string $email;

    #[AnonymizeProperty(
        type: 'pattern_based',
        weight: 2,
        options: [
            'source_field' => 'email',  // Use anonymized email as base
            'pattern' => '/(\\(\\d+\\))$/',  // Extract (number) at the end
            'pattern_replacement' => '$1',  // Keep the extracted pattern
        ]
    )]
    public string $username;  // Original: "hola@pepe.com(15)" → Anonymized: "john@example.com(15)"

    #[AnonymizeProperty(
        type: 'pattern_based',
        weight: 3,
        options: [
            'source_field' => 'email',
            'pattern' => '/(\\(\\d+\\))$/',
            'pattern_replacement' => '$1',
        ]
    )]
    public string $usernameCanonical;  // Same pattern as username
}
```

**Options**:
- `source_field` (string, required): Name of the field to use as base (e.g., 'email')
- `pattern` (string): Regex pattern to extract from original_value (default: `'/(\\(\\d+\\))$/'` for parentheses with number)
- `pattern_replacement` (string): Replacement pattern for extracted value (default: `'$1'` to keep as-is)
- `separator` (string): Separator between source field and pattern (default: `''`)
- `fallback_faker` (string): Faker type to use if source field is null (default: `'username'`)
- `fallback_options` (array): Options for fallback faker (default: `[]`)

**Behavior**:
- Extracts a pattern from the original value using the regex pattern
- Uses the anonymized value of `source_field` as the base
- Appends the extracted pattern to create the new value
- If `source_field` is null, uses `fallback_faker` instead

**Pattern Examples**:
```php
// Extract number in parentheses: "email@test.com(15)" → "(15)"
'pattern' => '/(\\(\\d+\\))$/'

// Extract ID suffix: "user@test.com-ID123" → "-ID123"
'pattern' => '/-ID(\\d+)$/'
'pattern_replacement' => '-ID$1'

// Extract custom suffix: "email@test.com-user-42" → "-user-42"
'pattern' => '/-user-(\\d+)$/'
'pattern_replacement' => '-user-$1'
```

**Important Notes**:
- The `source_field` must be processed **before** the pattern_based field (use `weight` to control order)
- The `source_field` value in the record will be the **anonymized** value if it was already processed
- If the pattern doesn't match, no pattern is appended (just the source field value)
- The faker automatically receives the full record with already anonymized values

### UTM Faker

The `utm` faker generates anonymized UTM (Urchin Tracking Module) parameters for marketing campaign tracking. Perfect for anonymizing campaign tracking data while maintaining realistic parameter formats.

**Use Case**: Anonymizing marketing campaign tracking parameters (utm_source, utm_medium, utm_campaign, utm_term, utm_content) in analytics databases.

**Example**:

```php
#[ORM\Entity]
#[Anonymize]
class MarketingCampaign
{
    #[AnonymizeProperty(
        type: 'utm',
        weight: 1,
        options: [
            'type' => 'source',  // utm_source
            'format' => 'snake_case',
        ]
    )]
    #[ORM\Column(length: 100)]
    private ?string $utmSource = null;

    #[AnonymizeProperty(
        type: 'utm',
        weight: 2,
        options: [
            'type' => 'medium',  // utm_medium
            'format' => 'snake_case',
        ]
    )]
    #[ORM\Column(length: 100)]
    private ?string $utmMedium = null;

    #[AnonymizeProperty(
        type: 'utm',
        weight: 3,
        options: [
            'type' => 'campaign',  // utm_campaign
            'format' => 'snake_case',
            'min_length' => 5,
            'max_length' => 30,
        ]
    )]
    #[ORM\Column(length: 255)]
    private ?string $utmCampaign = null;

    #[AnonymizeProperty(
        type: 'utm',
        weight: 4,
        options: [
            'type' => 'term',  // utm_term (search term)
            'format' => 'snake_case',
            'min_length' => 3,
            'max_length' => 20,
        ]
    )]
    #[ORM\Column(length: 255, nullable: true)]
    private ?string $utmTerm = null;

    #[AnonymizeProperty(
        type: 'utm',
        weight: 5,
        options: [
            'type' => 'content',  // utm_content
            'format' => 'snake_case',
        ]
    )]
    #[ORM\Column(length: 255, nullable: true)]
    private ?string $utmContent = null;
}
```

**Options**:

- `type` (string, required): UTM parameter type - `'source'`, `'medium'`, `'campaign'`, `'term'`, or `'content'` (default: `'source'`)
- `format` (string): Format style - `'snake_case'`, `'kebab-case'`, `'camelCase'`, `'lowercase'`, or `'PascalCase'` (default: `'snake_case'`)
- `custom_sources` (array): Custom list of sources to use instead of defaults (for `type: 'source'`)
- `custom_mediums` (array): Custom list of mediums to use instead of defaults (for `type: 'medium'`)
- `custom_campaigns` (array): Custom list of campaign patterns to use instead of defaults (for `type: 'campaign'`)
- `prefix` (string): Optional prefix to add to the generated value
- `suffix` (string): Optional suffix to add to the generated value
- `min_length` (int): Minimum length for generated values (for campaign/term/content)
- `max_length` (int): Maximum length for generated values (for campaign/term/content)

**Default Values**:

- **Sources**: google, facebook, twitter, linkedin, instagram, youtube, newsletter, direct, referral, bing, yahoo, reddit, pinterest, tiktok, snapchat
- **Mediums**: cpc, cpm, email, social, organic, referral, affiliate, display, banner, retargeting, newsletter, sms, push, in-app, video, audio, print
- **Campaigns**: Uses predefined patterns (spring_sale, product_launch, etc.) or generates random campaign names

**Examples**:

```php
// UTM source with default format
#[AnonymizeProperty(type: 'utm', options: ['type' => 'source'])]

// UTM medium with kebab-case format
#[AnonymizeProperty(type: 'utm', options: ['type' => 'medium', 'format' => 'kebab-case'])]

// UTM campaign with custom length
#[AnonymizeProperty(type: 'utm', options: ['type' => 'campaign', 'min_length' => 10, 'max_length' => 25])]

// UTM source with custom sources list
#[AnonymizeProperty(type: 'utm', options: ['type' => 'source', 'custom_sources' => ['partner_a', 'partner_b', 'partner_c']])]

// UTM term with prefix
#[AnonymizeProperty(type: 'utm', options: ['type' => 'term', 'prefix' => 'kw_'])]
```

### Copy Faker

The `copy` faker allows you to copy the anonymized value from another field. Perfect for cases where multiple fields should have the same anonymized value (e.g., `email` and `emailCanonical`).

**Use Case**: When you have fields that should be identical after anonymization (e.g., canonical versions of fields).

**Example**:
```php
#[ORM\Entity]
#[Anonymize]
class User
{
    #[AnonymizeProperty(type: 'email', weight: 1)]
    public string $email;

    #[AnonymizeProperty(
        type: 'copy',
        weight: 2,
        options: [
            'source_field' => 'email',  // Copy from anonymized email
        ]
    )]
    public string $emailCanonical;  // Will be same as email after anonymization
}
```

**Options**:
- `source_field` (string, required): Name of the field to copy from (e.g., 'email')
- `fallback_faker` (string): Faker type to use if source field is null (default: 'email')
- `fallback_options` (array): Options for fallback faker (default: `[]`)

**Behavior**:
- Copies the anonymized value from `source_field`
- If `source_field` is null, uses `fallback_faker` to generate a value
- The `source_field` must be processed **before** the copy field (use `weight` to control order)

**Complete Example: Email and Username with Patterns**:
```php
#[ORM\Entity]
#[Anonymize]
class UserAccount
{
    // Email is anonymized first
    #[AnonymizeProperty(type: 'email', weight: 1)]
    public string $email;

    // Username is constructed from email + pattern from original username
    #[AnonymizeProperty(
        type: 'pattern_based',
        weight: 2,
        options: [
            'source_field' => 'email',
            'pattern' => '/(\\(\\d+\\))$/',  // Extract (15) from original
            'pattern_replacement' => '$1',
        ]
    )]
    public string $username;  // Original: "hola@pepe.com(15)" → "john@example.com(15)"

    // UsernameCanonical is same as username (same pattern)
    #[AnonymizeProperty(
        type: 'pattern_based',
        weight: 3,
        options: [
            'source_field' => 'email',
            'pattern' => '/(\\(\\d+\\))$/',
            'pattern_replacement' => '$1',
        ]
    )]
    public string $usernameCanonical;  // Same as username

    // EmailCanonical is same as email (copied)
    #[AnonymizeProperty(
        type: 'copy',
        weight: 4,
        options: [
            'source_field' => 'email',
        ]
    )]
    public string $emailCanonical;  // Same as email
}
```

**Result after anonymization**:
- `email`: `hola@pepe.com` → `john@example.com`
- `emailCanonical`: `hola@pepe.com` → `john@example.com` (same as email)
- `username`: `hola@pepe.com(15)` → `john@example.com(15)` (email + pattern)
- `usernameCanonical`: `hola@pepe.com(15)` → `john@example.com(15)` (same as username)

## Using it from a DDD / hexagonal application

AnonymizeBundle is an **operations tool in the infrastructure layer**: console commands that rewrite rows of your
database copies with fake data. It has no entities of its own and talks to your tables through Doctrine DBAL.

### Two ways to select what is anonymized

Both paths are supported. The standard one is the default; the configuration one (since 1.5) is opt-in and needs no
attribute, trait or bundle type in your domain.

| | Standard Symfony host (default) | DDD / hexagonal host (opt-in, since 1.5) |
| --- | --- | --- |
| Entity selection | `#[Anonymize]` on the class | `nowo_anonymize.entities.<FQCN>` |
| Fields | `#[AnonymizeProperty]` on properties / embeddable properties | `nowo_anonymize.entities.<FQCN>.properties.<field>` |
| Embedded value objects | `#[ORM\Embedded]` + attributes on the embeddable | Doctrine path `embed.field` (XML `<embedded>` is read from the metadata) |
| `anonymized` flag | `AnonymizableTrait` | `mark_anonymized: true` and an `anonymized` column in your XML mapping |
| Custom provider | — | alias `AnonymizeMetadataProviderInterface` |
| Custom anonymizer service | `RowAnonymizerInterface` (or the deprecated `EntityAnonymizerServiceInterface`) | `RowAnonymizerInterface` (since 1.6: no Doctrine type) |
| Events | scalar accessors (the deprecated Doctrine getters still work until 2.0) | scalar accessors and `AnonymizeTarget` only (since 1.6) |

#### Standard Symfony host

Unchanged and zero-config: attributes on the mapped entity.

```php
#[ORM\Entity]
#[Anonymize(excludePatterns: ['status' => 'keep'])]
class Patient
{
    use AnonymizableTrait;

    #[ORM\Column] #[AnonymizeProperty(type: 'email', weight: 1)]
    private string $email;
    // ...
}
```

#### DDD / hexagonal host

Plain domain class, XML mapping, configuration:

```php
// src/Domain/Patient/Patient.php: no attribute, no trait
final class Patient
{
    private bool $anonymized = false;   // mapped in XML only if you want the flag

    public function __construct(
        private string $id,
        private string $email,
        private string $fullName,
        private ContactDetails $contact,   // embedded value object
    ) {}
}
```

```xml
<!-- config/doctrine/Patient.orm.xml -->
<entity name="App\Domain\Patient\Patient" table="patient">
    <id name="id" type="string" length="36"/>
    <field name="email" type="string"/>
    <field name="fullName" type="string" column="full_name"/>
    <field name="anonymized" type="boolean"/>
    <embedded name="contact" class="App\Domain\Patient\ContactDetails" column-prefix="contact_"/>
</entity>
```

```yaml
# config/packages/nowo_anonymize.yaml (dev / test only, like the bundle)
nowo_anonymize:
    entities:
        App\Domain\Patient\Patient:
            exclude_patterns: { status: 'keep' }
            mark_anonymized: true
            properties:
                email: { type: email, weight: 1 }
                fullName: { type: name }
                contact.phone: { type: phone }
```

All options are listed in [CONFIGURATION — entities](CONFIGURATION.md#entities-since-15). Attributes win where both
exist, so a codebase can move class by class. `nowo:anonymize:info`, `nowo:anonymize:run` and
`nowo:anonymize:generate-column-migration` use the same selection.

### What it touches

- Values are written with SQL `UPDATE` statements. Aggregates are not loaded, domain events are not raised and
  invariants are not checked. Run it only against copies (environment protection is on by default) and rebuild
  read models, search indexes and projections afterwards, for example from an `AfterEntityAnonymizeEvent` or
  `AfterAnonymizeEvent` listener.
- The `anonymized` flag is written for classes that use `AnonymizableTrait` or are configured with
  `mark_anonymized: true`, and only when the table has the column (see [Anonymization Tracking](#anonymization-tracking)).

### Keeping domain logic out of the attributes

When an aggregate needs consistent fake data across several columns, put that rule in an infrastructure service
and reference it with `#[Anonymize(anonymizeService: ...)]` or `anonymize_service:` in the configuration. It receives
the raw row (column => value) and returns the columns to update, so no entity is hydrated.

#### Standard Symfony host

Implement `Nowo\AnonymizeBundle\Service\RowAnonymizerInterface` (since 1.6). A service written for 1.5 on
`EntityAnonymizerServiceInterface` keeps working unchanged until 2.0: the bundle calls it exactly as before, with the
entity manager and the class metadata, and reports a deprecation once per class and run.

#### DDD / hexagonal host

`RowAnonymizerInterface` takes no Doctrine type: the bundle passes an `AnonymizeTarget` value object (entity class,
table, primary-key columns, field => column map, discriminator) next to the raw row. Inject your own connection if the
rule needs the database.

```php
use Nowo\AnonymizeBundle\Metadata\AnonymizeTarget;
use Nowo\AnonymizeBundle\Service\RowAnonymizerInterface;

final readonly class CustomerAnonymizer implements RowAnonymizerInterface
{
    public function supportsBatch(): bool { return false; }

    public function anonymizeRow(AnonymizeTarget $target, array $record, bool $dryRun): array
    {
        $id = $record[$target->getIdentifierColumns()[0]];

        return [
            $target->getColumnName('displayName') => 'Customer ' . $id,
            $target->getColumnName('email')       => sprintf('customer%s@example.invalid', $id),
        ];
    }

    public function anonymizeRows(AnonymizeTarget $target, array $records, bool $dryRun): array
    {
        return [];
    }
}
```

The rows read, the chunks, the include / exclude patterns, the UPDATE statements, the per-chunk transactions, the
dry run and the batch size are the same for both interfaces; a service that implements both is called through
`RowAnonymizerInterface`.

Custom value generators implement `Faker\FakerInterface`; value-level overrides go through `AnonymizePropertyEvent`
(change the value or skip the column). Per-class hooks: `BeforeEntityAnonymizeEvent` (row count, dry run) and
`AfterEntityAnonymizeEvent` (processed / updated counters). Since 1.6 a listener needs no Doctrine type:
`getEntityClass()`, `getTableName()`, `getTarget()` on the per-class and per-property events, `getPropertyName()`,
`getFieldName()` and `getColumnName()` on `AnonymizePropertyEvent`, `getEntityManagerName()` on
`BeforeAnonymizeEvent` / `AfterAnonymizeEvent`. Keep these classes in your infrastructure layer.

### Known limitations

- Configured entries are keyed by the exact class (no inheritance lookup), like `#[Anonymize]`, which is read on the
  class itself.
- Until 2.0 the events keep their deprecated Doctrine getters (`getEntityManager()`, `getMetadata()`,
  `getReflection()`, `getProperty()`) and constructors for standard hosts; build events in your tests with the
  `create()` factories.
- `BeforeEntityAnonymizeEvent` is informational: to leave a class out, remove it from the selection or narrow it with
  include / exclude patterns.

## Event System

The bundle provides a comprehensive event system for extensibility. You can listen to events to customize the anonymization process, modify anonymized values, or skip anonymization for specific conditions.

See [CONFIGURATION.md](CONFIGURATION.md) for complete event system documentation, including all available events, their properties, and detailed examples.

## Forms in Twig (REQ-TWIG-005)

Every UI form — bundle views and the demo apps — is a PHP Symfony Form Type (FormKit types when FormKit is in the stack) rendered with `form_start`, the REQ-TWIG-003 child loop and `form_end`; submit / cancel buttons may stay outside the loop:

```twig
{{ form_start(form) }}
    {% for child in form %}
        {% if not child.rendered %}
            {{ form_row(child) }}
        {% endif %}
    {% endfor %}
    <button type="submit">Save</button>
{{ form_end(form) }}
```

CSRF-only actions (delete, logout-style buttons, toggles) use an empty Form Type too, and login forms map `_username` / `_password` / `_csrf_token` (token id `authenticate`) on a Form Type. Host overrides and demos must not reintroduce raw `<form>` / `<input>` / `<textarea>` / `<select>` markup: `make check-no-raw-html-form` (part of `make release-check`) fails when it appears.
