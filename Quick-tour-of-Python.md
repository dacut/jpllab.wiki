# The definitive tutorial
[The Python Tutorial](https://docs.python.org/3/tutorial/) is a well written guide to learning Python. For those who are unfamiliar with the language, we recommend taking the time to go through it.

Keeping a browser tab open to [The Python Standard Library guide](https://docs.python.org/3/library/) is also recommended.

This is a quick 30-minute overview to get us through the lab.

# Types
Python is a strong, dynamically typed language.

**Strong**:

    >>> "3" + 3
    Traceback (most recent call last):
      File "<stdin>", line 1, in <module>
    TypeError: cannot concatenate 'str' and 'int' objects

**Dynamic**:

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

The only automatic conversions are amongst the numeric types (int -> float -> complex) and to bool.

Strings can span multiple lines with triple quotes:

    """
    This is an example
    of a multi-line string.
    """

# Operators
The usual mathematical operators are available, but the behavior might be surprising in a few cases.

    * `+`: Arithmetic addition or sequence concatenation.
        * `3 + 2 == 5`
        * `4.0 + 7 == 11.0`
        * `"a" + "b" == "ab"`
    * `-`: Arithmetic subtraction
        * `3 - 2 == 1`
        * `4.0 - 7 == -3.0`
    * `*`: Arithmetic multiplication or sequence repetition.
        * `3 * 2 == 6`
        * `4.0 * 7 == 28.0`
        * `"a" * 5 == "aaaaa"`
    * `/`: Arithmetic division. In Python 3 or Python 2 with `from __future__ import division`, integral division is a float.
        * Python 2 without `from __future__ import division`: `3 / 2 == 1`
        * Python 3, Python 2 with `from __future__ import division`: `3 / 2 == 1.5`
    * `//`: Integral division, rounded toward -∞ (not zero, like how C does it) [(why?)](http://python-history.blogspot.com/2010/08/why-pythons-integer-division-floors.html):
        * `3 // 2 == 1`
        * `-3 // 2 == -2`
    * `%`: Remainder or string substitution (though many prefer the `.format()` method on strings now).
        * `3 % 2 == 1`
        * `-3 % 2 == 1`
        * `"Hello %s. Your account balance is %.2f." % ("Bob", 34.70)`
        * `"Hello %(name)s. %(name)s is a nice name. %(other)s would agree." % {"name": "Bob", "other": "Alice"}`

Bitwise operators are `&`, `|`, and `^` (and, or, exclusive-or).

    assert 3 & 5 == 1
    assert 3 | 5 == 7
    assert 3 ^ 5 == 6

As in C, assignment may be combined with these operators:

    x = 7
    x += 3
    assert x == 10

However, there are no increment or decrement (`++`, `--`) operators. Use `+= 1` and `-= 1` instead.

# Indentation
Blocks are denoted via indentation. Convention is to use four spaces. Per [PEP-8, the official Python style guide](https://www.python.org/dev/peps/pep-0008/), only barbarians use tabs.

    for pole in circuit.poles:
        if pole.real > 0:
            print("Pole found in positive real half-plane; system might be unstable.", file=stderr)

# Conditional tests
The usual conditions from most languages are available: `<`, `<=`, `==`, `!=`, `>=`, `>`.

Short circuit Boolean evaluation is available through the `and`, `or`, and `not`:

    if False and x > 3: # The x > 3 test is never evaluated.
        raise ValueError("Invalid input")

     if True or y == 0: # The y == 0 test is never evaluated.
         return

Note that `==` is value equality, not object identity. To test object identity, use `is` or `is not`:

    a = {1: 2}
    b = {1: 2}
    
    assert a == b
    assert a is not b

The syntax for testing membership is `in` or `not in`:

    a = [1, 2, 3, 4]
    assert 3 in a
    assert None not in a

# Control structures
Python does not have many control structures: `if`, `for`, `while`, `with`, and `try`/`except`/`finally`. Notably, there's no `switch`, `match`, or `case`. In-line assignment is not allowed, which makes for unusual idioms.

    with open("/home/user/.zshrc", "r") as ifd:
        with open("/home/user/.zshrc.new", "w") as ofd:
            while True:
                c = fd.read(1)
                if c == "": # End-of-file
                    break
                elif c == "#": Strip comments
                    while True:
                        c = fd.read(1)
                        if c in ("", "\n"):
                            ofd.write(c)
                            break
                else:
                    ofd.write(c)

`for` loops iterate over anything that is iterable:

    for i in range(10): # i takes on values from 0 to 9
    for x in [1, 2, 3, 4]:
    for c in "Hello world":
    for line in open("/home/user/.zshrc", "r"):

Both `while` and `for` can have an `else` clause that is executed if the loop is not terminated with a `break`:

    for line in open("/home/user/.zshrc", "r"):
        if "#" in line: # Comment found
            break
    else:
        print("No comment found in .zshrc")

`try`/`except`/`finally` are used in exception handling:

    try:
        raise ValueError("Whoa")
    except Exception as e:
        # This will execute since ValueError inherits from Exception
        pass
    else:
        # Yes, you can have else clauses here, too. This is executed if the
        # try block does not exit with an exception. If an exception is raised
        # here, however, it is not caught here.
        pass
    finally:
        # This is executed regardless of how the block exits.
        fd.close()

# Boolean coercion
The following built-in values are considered `False`:
    * Numerically zero values: `0`, `0.0`, `0+0j`
    * Empty strings and byte sequences: `""`, `u""`, `b""`
    * Empty lists, tuples, sets, and dicts: `[]`, `()`, `set([])`, `{}`

All other values are considered `True`.

# Functions
Functions are defined using the `def` keyword.

    def fibonacci(n):
        """
        Compute the nth Fibonacci number.
        """
        if n <= 1:
            return 1
        return fibonacci(n - 1) + fibonacci(n - 2)

You may specify parameters positionally or via name:

    from math import sqrt
    def distance_from_origin(x, y):
        return sqrt(x * x + y * y)
    
    assert distance_from_origin(y=4, x=3) == 5.0

All named arguments must come after all positional arguments. This is illegal:

    distance_from_origin(y=4, 3) # SyntaxError: positional argument follows keyword argument

Default values may be specified when defining the function. All defaulted parameters must follow non-defaulted parameters:

    def distance_from_origin(x, y=0):
        return sqrt(x * x, y * y)
    
    assert distance_from_origin(10) == 10.0

Caution! Default values retain any mutations.

    def repeat(n, value=[None]):
        value *= n # might modify default value!
        return value
    
    assert repeat(3, [1]) == [1, 1, 1, 1, 1])
    assert repeat(2) == [None, None] # default value modified!
    assert repeat(2) == [None, None, None, None]

Functions can accept variable numbers of arguments:

    >>> def varargs(*args, **kw):
    ...     # args is a tuple of positional arguments
    ...     # kw is a dict of named arguments
    ...     print("Positional arguments: %r" % (args,)) # We need to tuplize args.
    ...     print("Keyword arguments: %r" % kw)
    
    >>> varargs(1, 2, 3, x=4, y=5)
    Positional arguments: (1, 2, 3)
    Keyword arguments: {'x': 4, 'y': 5}

# Classes
The elevator summary: Python supports multiple inheritance. The `self` parameter is explicit. The root of the object hierarchy is `object`. Constructors are named `__init__`, destructors are rarely needed but are called `__del__`. Converting an object to string is via the `__str__` method; printing it on the REPL is `__repr__`.

Here's an example of a Python class.

    class Parser(BaseParser): # Inherits from BaseParser
        """
        Imaginary parser to show off Python classes.
        """
        parser_name = "Lab Parser" # class-wide member
        
        def __init__(self, fd):
            super(BaseParser, self).__init__() # Call the superclass constructor
            self.fd = fd
        
        @property
        def filename(self): # This makes filename accessible as a property.
            return self.fd.filename # Get it from the file object.
        
        def read(self, *args, **kw):
            """
            Return the next amount of data from the underlying file.
            """
            return self.fd.read(*args, **kw)
        
        def __repr__(self):
            """
            Customize the representation of this on the REPL.
            """
            return "Parser, reading %s" % self.filename
        
        @classmethod
        def open_filename(cls, filename):
            """
            This is a class method; similar to a static method, but the class
            used to call it is passed as the first parameter.
            """
            return cls(open(filename, "r"))
        
        @staticmethod
        def remove_newlines(s):
            """
            This is a static method. Basically, it's a function that is scoped
            to the namespace of the class.
            """
            return s.replace("\n", "")

By convention, properties and methods starting with a single underscore (e.g. `_internal_state`) are not intended for public use. Properties and methods starting with double underscores (e.g. `__secret_info`) have their name mangled to make them semi-private; these are rarely used.

Members with double underscores before and after the name are special. In addition to `__init__`, `__del__`, `__str__`, and `__repr__`, there are numeric methods like `__add__` (overloads the `+` operator), `__setitem__` (overloads e.g. `x[0] = None`), etc. [The Python Language Reference](https://docs.python.org/3/reference/datamodel.html#basic-customization) has details on the special names available.

# Modules and packages
As seen earlier, external functionality in libraries can be imported. There are two forms of the import statement:

    import os               # Everything in the os module is available as os.name
    from os import environ  # Bring just environ in, unadorned.

Packages combine modules into a directory structure. To make a directory appear to be a package:

* The directory must be listed in `sys.path`. This is initialized from the `$PYTHONPATH` environment variable.
* The directory must have a file named `__init__.py`. This can be empty, or it can define top-level functions, classes, and variables.
