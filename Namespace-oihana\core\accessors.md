# Namespace `oihana\core\accessors`

Helper functions for safely accessing and manipulating nested keys/properties  
in arrays or objects, supporting dot notation (or custom separators) and  
automatic path creation.

---

## Overview

The `oihana\core\accessors` namespace provides a set of utilities to **get**, **set**, **delete**, and **check** keys or properties on mixed nested data structures (arrays or objects), with support for:

- Nested keys using separators (default `.`)
- Automatic creation of intermediate levels on set operations
- Safe retrieval with default values
- Type consistency enforcement (array vs. object)
- Wildcard deletion (`*` and `foo.bar.*`)

These helpers allow working transparently with heterogeneous data structures while avoiding common pitfalls of PHP dynamic typing and nested access.

---

## Functions

### `getKeyValue(array|object $document, string $key, mixed $default = null, string $separator = '.', ?bool $isArray = null): mixed`

Retrieve a value by key (supports nested paths).

- Returns the found value or the provided default if not found.
- Throws `InvalidArgumentException` if the forced type is inconsistent with the actual data.

**Example:**

```php
$data = ['user' => ['name' => 'Alice']];
$name = getKeyValue($data, 'user.name'); // 'Alice'
$age = getKeyValue($data, 'user.age', 30); // 30 (default)
```