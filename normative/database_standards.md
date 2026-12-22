# Database Standards

> **Version**: 2.0.0
> **Context**: WordPress Data Persistence & Custom Schema

Choosing the right storage engine is critical for WordPress performance. Antonella v2 supports native WP entities, custom SQL schemas via the base `Model` class, and plugin options.

## Persistence Strategy: Models vs. WP_Query

### 1. WP_Query (Native CPTs)
Use **ONLY** when the data:
- Requires a standard WP Admin editor.
- Needs native categorization (Categories/Tags).
- Is primarily editorial content (Posts, Pages, Portfolios).

### 2. Models (Custom Tables)
Use for **EVERYTHING ELSE**, specifically:
- High-volume transactional data (Logs, Orders, Bookings).
- Data that requires complex relational queries (JOINs).
- Metadata that doesn't fit the "Post" mental model.

## Declaring Custom Tables

Tables are declared in `config/database.php` in a structured format — the runtime builds and executes the `CREATE TABLE` itself (with `$wpdb->prefix` and the correct charset/collation) on activation, and re-checks missing tables at runtime:

```php
return [
    'tables' => [
        [
            'name'    => 'bookings',
            'columns' => 'id BIGINT(20) unsigned NOT NULL AUTO_INCREMENT, customer_name VARCHAR(191) NOT NULL, created_at DATETIME DEFAULT CURRENT_TIMESTAMP, PRIMARY KEY (id), KEY customer_name (customer_name)',
        ],
    ],

    // Columns added to existing tables on activation:
    // 'updates' => [
    //     'bookings' => [
    //         ['name' => 'status', 'definition' => 'VARCHAR(50) NOT NULL DEFAULT "pending"'],
    //     ],
    // ],
    'updates' => [],

    // Uninstall behavior: options are always deleted; custom tables are
    // preserved by default. Set true only if the plugin owns disposable data.
    'drop_tables_on_uninstall' => false,
];
```

Never hardcode `wp_` or a charset — the runtime applies `$wpdb->prefix` and `$wpdb->get_charset_collate()` automatically.

## Model Implementation (The v2 Way)

Extend the base `Model` class — it encapsulates `$wpdb` entirely. Never leak globals or raw SQL into the rest of the application.

```php
namespace Antonella\MYPLUGIN\Models;

use Antonella\MYPLUGIN\Models\Model;

class Booking extends Model
{
    protected static string $table = 'bookings';
}
```

```php
// Usage — all static, all prepared internally:
Booking::find($id);
Booking::where('customer_name', $name);
Booking::insert(['customer_name' => $name]);
Booking::update($id, ['customer_name' => $new]);
Booking::delete($id);
```

Write custom queries in the Model only when the base methods don't fit, always with `$wpdb->prepare()`.

## Data Integrity Rules

1. **Prepared Statements**: Use `$wpdb->prepare()` for **ALL** queries containing variables. No exceptions. (Table/identifier names cannot be placeholders — validate them with a strict whitelist regex instead.)
2. **Prefixing**: The runtime prefixes table names with `$wpdb->prefix` — never hardcode `wp_` anywhere (neither in config nor in queries; use `$wpdb->prefix` in custom SQL).
3. **Primary Keys**: Custom tables must always have an `id` BIGINT(20) NOT NULL AUTO_INCREMENT primary key.
4. **Indexes**: Add indexes to columns used in `WHERE`, `JOIN`, or `ORDER BY` clauses.

## Uninstall Behavior

- **Options are always deleted** on uninstall.
- **Custom tables are preserved by default** — deactivating or even deleting a plugin never destroys user data silently.
- Set `drop_tables_on_uninstall => true` only when the data is truly disposable (caches, logs, session state).
