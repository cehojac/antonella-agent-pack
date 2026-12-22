# OOP Standards

> **Version**: 2.0.0
> **Context**: PHP Object-Oriented Programming within the Antonella Framework

Enforce clean, encapsulated PHP classes in all plugins to prevent runtime errors and improve long-term maintainability.

---

## 1. Encapsulation: Never Access Private Properties Directly

All class properties should be declared `private` or `protected`. External classes must interact with them only through **public methods**.

### ❌ Wrong
```php
$service = new PricingService();
$rate = $service->taxRate; // undefined behavior — breaks encapsulation
```

### ✅ Correct — Using a Getter

```php
class PricingService
{
    private float $taxRate;

    public function __construct(float $taxRate)
    {
        $this->taxRate = $taxRate;
    }

    public function getTaxRate(): float
    {
        return $this->taxRate;
    }
}
```

---

## 2. Rules

1. **Never** access private or protected properties directly from outside the class.
2. **Implement** getter/setter methods for private properties that need external access.
3. **Declare types** explicitly on properties, parameters and returns (PHP 8+).
4. **Constructor injection**: pass collaborators (Services, Models) through the constructor — never instantiate dependencies inside methods or pull from globals.
5. **Config files are data**: `config/*.php` files return plain arrays — no classes, no logic, no side effects. Behavior belongs in `src/`.

---

## 3. Quality Gate

- ✅ No class accesses a private property of another class directly.
- ✅ All external interactions go through public methods.
- ✅ Dependencies are constructor-injected.
- ✅ Verified before running **04-audit-and-release**.
