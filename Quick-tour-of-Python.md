# Types
Python is a strong, dynamically typed language.

*Strong*:
    >>> "3" + 3
    Traceback (most recent call last):
      File "<stdin>", line 1, in <module>
    TypeError: cannot concatenate 'str' and 'int' objects

*Dynamic*:
    >>> x = "3"
    >>> x = 3

The basic types in Python are:
* `NoneType`: one instance of this, `None`. This is the equivalent of null in most other languages.
* `bool`: either `True` or `False`.
* `int`: signed integer. Older versions of Python distinguished between `int` (32-bit) and `long` (> 32-bit), but this is no longer relevant. Examples: `0`, `42`, `-127`, `0xdeadbeef`, `0b1000_1100_1110`, `0o777`, `9_102_701`.
* `float`: double precision floating point number. Examples: `-3.14`, `6.022e+23`, `6.67e-11`, `float.fromhex('0x1.91eb851eb851fp+1')`.
* `complex`: double precision complex number. Examples: `3+4j`, `-0.707j`.
* `str` (Python 3) or `unicode` (Python 2): Immutable sequence of Unicode characters. (Usually 16-bit with surrogates.)
    * Python 2: `u"Hello world"`, `u'Hello world'`, `u"This has\na newline"`, `ur"This has a\nbackslash n"`
    * Python 3: `"Hello world"`, `'Hello world'`, `"This has\na newline"`, `r"This has a\nbackslash n"`, `u"This is accepted for backwards compatibility"`.
* `bytes` (Python 3) or `str` (Python 2): Immutable sequence of octets with undefined encoding. Semantics differ slightly between Python 2 and Python 3.
    * Python 2: `"Hello world"`, `u'This has\ta tab'`, `r"This has a\tbackslash t"`, `b"This is accepted for forwards compatibility"`.
    * Python 3: `b"Hello world"`, `b'This has\ta tab'`, `rb"This has a\tbackslash t"`.
* `tuple`: immutable sequence of objects of mixed types. Examples: `(1, 2, 3)`, `("a", None)`, `("Single element",)`, `()`
* `list`: mutable sequence of objects of mixed types. Examples: `[1, 2, 3]`, `["a", None]`, `["Single element"]`, `[]`
* `set`: mutable set of immutable types. Examples: `{1, 2, 3}`, `set([None, ()])`
* `dict`: mutable hash table. Keys must be immutable. Examples: `{1: 2, 3: 4}`, `{5: [], "hello": {"foo": "bar"}}`, `dict([(1, 2), (3, 4)])`.
