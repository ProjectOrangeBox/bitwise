# Bitwise Flag Manager

`src/BitWise.php` provides a fluent API for defining and working with named bitwise flags. Instead of tracking raw integers, you can register symbolic names and toggle them using expressive helpers.

## Core Features

- Register bits with human-readable names (`addBit`, `addBits`).
- Turn individual or multiple bits on/off (`turnOn`, `turnOff`), reset state, and check status (`isSet`, magic `__get`).
- Retrieve bit definitions or integer masks (`hasBit`, `getInt`) with helpful exceptions when references are invalid.
- Built-in constants for `ALWAYS`, `NONE`, and `EVERYTHING` to simplify common checks.
- Chainable methods for concise flag management flows.

## Exception Handling

- `src/exceptions/BitNotFound.php` defines `BitNotFound`, thrown when code references a bit that has not been registered.

## Usage Overview

```php
use orange\bitwise\BitWise;

// not a singleton - getInstance() (via Factory) returns a new instance every call
$bitwise = BitWise::getInstance(['error', 'warning']);
$bitwise->turnOn('error');

if ($bitwise->warning) {
    // flag still off
}

$bitwise->turnOn('warning')->turnOff('error');

if ($bitwise->isSet('warning')) {
    // perform logic
}
```

## Testing

The `unittest/tests/` folder contains example tests you can adapt for integrating the class into your own suite. Run them with `sh unittest/runUnitTests.sh`.
