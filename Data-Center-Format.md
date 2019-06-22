This page describes the `.dat` data center format used by TERA. C-like primitive types, `enum`s, and `struct`s will be used.

* `bool` is equivalent to `uint8` but only allows the values `true` (`1`) and `false` (`0`).
* Integers are little endian.
* `float` and `double` are IEEE 754 `binary32` and `binary64`, respectively.
* `string`s are written as `NUL`-terminated UTF-16LE.