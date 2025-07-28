# Namespace oihana\core\accessors

Helper functions for safely accessing and manipulating nested keys/properties in arrays or objects, supporting dot notation (or custom separators) and automatic path creation.

## 🧾 Overview

The `oihana\core\accessors` namespace provides a set of utilities to **get**, **set**, **delete**, and **check** keys or properties on mixed nested data structures (arrays or objects), with support for:

- Nested keys using separators (default `.`)
- Automatic creation of intermediate levels on set operations
- Safe retrieval with default values
- Type consistency enforcement (array vs. object)
- Wildcard deletion (`*` and `foo.bar.*`)

These helpers allow working transparently with heterogeneous data structures while avoiding common pitfalls of PHP dynamic typing and nested access.

## 📚 Documentation

Read the namespace documentation for more examples and informations : 
- 👉 https://bcommebois.github.io/oihana-php-core/namespaces/oihana-core-accessors.html

## ✨ Functions

Unified access for both arrays and objects:
- Read: getKeyValue()
- Write: setKeyValue()
- Delete: deleteKeyValue() (supports wildcards: *, foo.bar.*)
- Exists: hasKeyValue()
- Validation and traversal: assertDocumentKeyValid(), resolveReferencePath()

Designed for safely accessing and modifying deep nested structures with dot notation support and automatic path creation.

### getKeyValue()

`getKeyValue(array|object $document, string $key, mixed $default = null, string $separator = '.', ?bool $isArray = null): mixed`

Retrieve a value by key (supports nested paths).

- Returns the found value or the provided default if not found.
- Throws `InvalidArgumentException` if the forced type is inconsistent with the actual data.

**Example:**

```php
$data = ['user' => ['name' => 'Alice']];
$name = getKeyValue($data, 'user.name'); // 'Alice'
$age = getKeyValue($data, 'user.age', 30); // 30 (default)
```

### setKeyValue()

`setKeyValue(array|object $document, string $key, mixed $value, string $separator = '.', ?bool $isArray = null): array|object`

Set a value by key, creating intermediate arrays or objects if needed.

**Example:**

```php
$data = [];
$data = setKeyValue($data, 'user.name', 'Bob');
/*
$data : [ 'user' => [ 'name' => 'Bob' ] ]
*/
```

### deleteKeyValue()

`deleteKeyValue(array|object $document, string $key, string $separator = '.', ?bool $isArray = null): array|object`

Delete a key or property. Supports wildcards (* or foo.bar.*).

**Example:**

```php
$data = ['user' => ['name' => 'Carol', 'age' => 25]];
$data = deleteKeyValue($data, 'user.age');
/*
$data:
[
  'user' => 
  [
    'name' => 'Carol'
  ]
]
*/
```
### hasKeyValue()

`hasKeyValue(array|object $document, string $key, string $separator = '.', ?bool $isArray = null): bool`

Check if a key exists, including nested paths.

**Example:**

```php
$data = (object)['user' => (object)['email' => 'x@example.com']];
$exists = hasKeyValue($data, 'user.email'); // true
$missing = hasKeyValue($data, 'user.phone'); // false
```
