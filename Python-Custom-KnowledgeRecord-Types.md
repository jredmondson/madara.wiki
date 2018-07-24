Madara's `KnowledgeBase` and `KnowledgeRecord` support several useful types natively: integers, doubles, vectors of both, strings, and blobs. Where appropriate, it is best to use those types. They will be accessible by any `KnowledgeBase`, and a variety of useful functions will work with them, including overloaded math operators and indexing operations. For types which cannot easily be represented by those native types, `KnowledgeRecord`, and thus `KnowledgeBase`, can store an [`Any`](https://madara.readthedocs.io/en/latest/d6/dde/classmadara_1_1knowledge_1_1Any.html) type, provided by Madara, which can in turn store custom types directly.

Table of Contents
=================

   * [Supported Types](#supported-types)
   * [The `Any` Class](#the-any-class)
   * [Manipulating `Any` Objects](#manipulating-any-objects)
   * [`Any` with `KnowledgeRecord` and `KnowledgeBase`](#any-with-knowledgerecord-and-knowledgebase)

# Supported Types

To be supported by `Any` a type must be implemented in C++ and be default constructible, copy constructible, and support serialization via the [Cereal Library](https://github.com/USCiLab/cereal). This includes all STL container types and primitive types. Note for Shield AI developers: any type which supports the internal "BufferedStore" class will also support `Any`.

To be used from Python, a custom type must be [registered within C++ code](Custom-KnowledgeRecord-Types#type-registration), or with the predefined `Any.register*` functions provided in the Python port for various commonly used types.

## Loading External Types

Custom types may only be defined in C++, but can be made available to Python via a [shared library](Custom-KnowledgeRecord-Types#packaging-custom-types). To load a shared library, use the `ctypes.cdll.LoadLibrary()` or `ctypes.windll.LoadLibrary` calls. To ensure successful linking, ensure `madara.so` is loaded first. For example:

```
from madara.knowledge import *
import ctypes;
ctypes.cdll.LoadLibrary("libdatatypes.so"); # replace with your library's name
```

# The `Any` Class

The Python port provides a version of the C++ implementation of `Any`. To create an `Any`, construct it with the name of a registered class:

```
/**** C++ code ****/
struct Point {
  double x, y, z;
};
// Some details omitted, see C++ version documentation for more.

// Register the above
Any::register_type<Point>("point");
/**** Python code ****/
// Register C++ type std::map<std::string, std::string> with tag "smap"
Any.register_string_string_map("smap")

point = new Any("point")
map = new Any("smap")
```

These `Any` objects now hold ownership of a default constructed C++ object. They will be garbage collected automatically by Python.

# Manipulating `Any` Objects

To access fields and contained elements of the held object, `Any` implements the `__getattr__` special function, allowing access like any other attribute:

```
xref = point.x;
```

In the above example, `xref` is an instance of the `AnyRef` class. The `AnyRef` acts much like `Any` itself, and has most of the same methods, but doesn't own the object it points to. It also does not extend the lifetime of that object. It acts like a C pointer. If the `Any` it was constructed from is destroyed, it will be left dangling, so be careful keeping these objects long-term.

You can modify the data held by the C++ object pointed to by an `AnyRef` using the `assign()` method. You can also set fields like attributes:

```
xref.assign(2);
point.y = 3.5;
```

An `AnyRef` (or `Any` itself) can be converted to various types, the ones supported natively by `KnowledgeRecord`. Typically, you'll use `to_integer()`, `to_double()`, or `to_string()`:

```
double x = xref.to_double(); // == 2
double y = point.y.to_double(); // == 3.5
```

These are also accessible with the `int()`, `float()`, and `str()` standard python functions.

You can use normal indexing to access elements of the held type, if it supports indexing by integer or string:

```
fooRef = map["foo"]; // Creates a new entry in the map, fooRef holds an AnyRef
map["bar"] = "world";
fooRef.assign("hello");
foo = str(fooRef); // == "Hello"
bar = map["bar"].to_string(); // == "World"
```

You can also call `size()` to call that method on the held object, if it supports it, and `list_fields()` to get a list of field names supported by `ref()`.

# `Any` with `KnowledgeRecord` and `KnowledgeBase`

You can store `Any` within `KnowledgeRecord`, and in turn into `KnowledgeBase`. To store an `Any` in a `KnowledgeRecord`, simply construct the record with the `Any` object:

```
pointRecord = KnowledgeRecord(point);
```

If you have a `KnowledgeRecord`, you can get its contents as an `Any` using the `to_any()` method:

```
p = pointRecord.to_any();
```

This will work on any `KnowledgeRecord`. If it contains an `Any`, you will get a copy of it. If it doesn't, you will get a copy of the stored data held within a new `Any`. To access that data, be sure to register the appropriate types using the `Any.register*` static methods.

You can store an `Any` into a `KnowledgeBase` using the `set()` method:

```
kb = new KnowledgeBase;
kb.set("pointKey", point);
```

To get an `Any` from the `KnowledgeBase`, use the `get()` method to retrieve a `KnowledgeRecord` as usual, then call `to_any()` on it.