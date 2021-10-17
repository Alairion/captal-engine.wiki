# Captal foundation tutorial

# Maths

Defined in <captal_foundation/math.hpp>  
Captal foundation contains a math module, it defines vectors and matrix and common functions to manipulate them. Note: this is not a 3D maths tutorial, it only describe the available functions and data structures. 

## Vectors 

#### Overview

`cpt::foundation::vec<T, Size>` is the vector type, it is an array (it has `[c/r]begin()`, `[c/r]end()`, `size()`, `operator[]` member functions), but vecs must have a size in the range [2; 4], all vecs also have `x()`, `y()`, `z()`, `w()` member functions depending on Size (there are partial specializations for them).  

#### Construction

Vecs are constructible from a single value, in which case all components will have this value: `cpt::vec3f{0.5f} == cpt::vec3f{0.5f, 0.5f, 0.5f}`.   
You can also construct them with all values defined: `cpt::vec4f{2.5f, 1.5f, -0.5f, -2.0}`.  
And they also support composition with a smaller vector type, `vec4` can be constructed from a `vec3` and a scalar: `cpt::vec4i{cpt::vec3i{1}, 0} == cpt::vec4i{1, 1, 1, 0}` and `cpt::vec4i{0, cpt::vec3i{1}} == cpt::vec4i{0, 1, 1, 1}`. Same goes for `vec3` which can be constructed from a `vec2` and a scalar.  
Vecs can be "trunc" another vec when constructed, it means that you can construct a `vec2` with a `vec4` to only keep the `x` and `y`: `cpt::vec2f{cpt::vec4f{3.0f, 1.0f, 0.0f, 5.0f}} == cpt::vec2f{3.0f, 1.0f}`.  

#### Operations

Vecs are comparable (== and the C++20 <=> operator are defined).   
They support the common arithmetic operators `+`, `-`, `*`, `/`, and their assignment form `+=`, `-=`, `*=`, `/=`. None of this operators have a scalar version, but since you can construct a vec from a scalar you can still do `v /= 2.0f` with something like this: `v /= cpt::vec3f{2.0f}`.

#### Functions

There are `dot`, `cross`, `length`, `normalize` and `distance` functions defined in `cpt::foundation` namespace. You already know what they do because they are the commonest operations performed on vectors.

#### Typedefs

Here is a list of all vecs typedefs:

| Name      | Equivalent
| :-----:   | :---------:
| `vec2<T>` | `vec<T, 2>`
| `vec2f`   | `vec<float, 2>`
| `vec2d`   | `vec<double, 2>`
| `vec2i`   | `vec<std::int32_t, 2>`
| `vec2u`   | `vec<std::uint32_t, 2>`
| `vec3<T>` | `vec<T, 3>`
| `vec3f`   | `vec<float, 3>`
| `vec3d`   | `vec<double, 3>`
| `vec3i`   | `vec<std::int32_t, 3>`
| `vec3u`   | `vec<std::uint32_t, 3>`
| `vec4<T>` | `vec<T, 4>`
| `vec4f`   | `vec<float, 4>`
| `vec4d`   | `vec<double, 4>`
| `vec4i`   | `vec<std::int32_t, 4>`
| `vec4u`   | `vec<std::uint32_t, 4>`

## Matrices

#### Overview

`cpt::foundation::mat<T, Rows, Cols>` is the matrix type, it is an array of vectors (it has `[c/r]begin()`, `[c/r]end()`, `size()`, `operator[]` member functions), but, same as vecs, mats must have a count of rows and cols in the range [2; 4], all mats also have `x()`, `y()`, `z()`, `w()` member functions depending on Rows (there are partial specializations for them).  
Mats are row major (because it is the standard way to access bidimensionnal arrays in most programming languages), most shader languages support them (example: `layout(row_major)` in GLSL), it generally have no impact on performances since it only change the way the GPU will fetch data. If you use an old shader that only use col major matrices, you can transpose the matrices on CPU side using the `transpose` function.

#### Construction

Mats have only two constructors, and one of them is reserved for square matrices (i.e. `Cols == Rows`).  
The first constructor is simply a constructor that take `Rows` vecs of `Cols` values for example: `cpt::mat<float, 3, 2>{{1.2f, 1.0f}, {2.0f, 3.14f}, {3.2f, 5.8f}}`.  
The second constructor is the identity matrix constructor, it uses a "tag" for this and only works for square matrices, for example: `cpt::mat3f{cpt::identity} == cpt::mat3f{{1.0f, 0.0f, 0.0f}, {0.0f, 1.0f, 0.0f}, {0.0f, 0.0f, 1.0f}}`.

#### Operations

Mats are comparable (== and the C++20 <=> operator are defined).   
They support the common arithmetic operators `+`, `-`, `*`, `/`, and their assignment form `+=`, `-=`, `*=`, `/=`. Binary `*` also support matrix-vector and vector-matrix multiplications.

#### Functions

The module defines the `transpose` functions, which does what it is supposed to do. There is also the `determinant` for all 2x2, 3x3 and 4x4 squares matrices.  
They are matrix "construction" functions: `translate`, `rotate`, `scale`, `model`, `orthographic`, `perspective`, `look_at`. These construction functions construct a new matrix.  
`translate`, `rotate`, `scale` functions return respectively a translation, rotation or scaling matrix. You can combine them with multiplications, or directly use one of the two `model` functions that does it for you, example: `scale(factor) * rotate(angle, axis) * translate(translation) == model(translation, angle, axis, factor)`. The other `model` function take a last parameter, a vector, that specify the origin of the transformation.  
`orthographic`, `perspective` functions construct respectively a orthographic projection matrix, or a perspective projection matrix.  
`look_at` function constructs the look-at matrix.

#### Typedefs

Here is a list of all mats typedefs (only square matrices):

| Name      | Equivalent
| :-----:   | :---------:
| `mat2<T>` | `mat<T, 2, 2>`
| `mat2f`   | `mat<float, 2, 2>`
| `mat2d`   | `mat<double, 2, 2>`
| `mat2i`   | `mat<std::int32_t, 2, 2>`
| `mat2u`   | `mat<std::uint32_t, 2, 2>`
| `mat3<T>` | `mat<T, 3, 3>`
| `mat3f`   | `mat<float, 3, 3>`
| `mat3d`   | `mat<double, 3, 3>`
| `mat3i`   | `mat<std::int32_t, 3, 3>`
| `mat3u`   | `mat<std::uint32_t, 3, 3>`
| `mat4<T>` | `mat<T, 4, 4>`
| `mat4f`   | `mat<float, 4, 4>`
| `mat4d`   | `mat<double, 4, 4>`
| `mat4i`   | `mat<std::int32_t, 4, 4>`
| `mat4u`   | `mat<std::uint32_t, 4, 4>`

## Indices

The math module defines the `cpt::foundation::indices` namespace that contains 4 constant values: `x = 0`, `y = 1`, `z = 2`, `w = 3`. By importing this namespace in the desired scope, you can use those constants to access matrices and vector without using integer indices nor member functions (which add a `()` that may be harder to read). Example:
```cpp
using namespace cpt::indices;

cpt::vec3f point{cpt::vec2f{1.0f}, 0.0f};
cpt::vec3f other{12.0f, 3.14f, 2.0f};
point[x] = other[x] * other[y] * other[z];

cpt::mat3f mat{};
mat[x][x] = point[x];
mat[y][y] = point[y];
mat[z][z] = point[z];
```

# Encoding 

Defined in <captal_foundation/encoding.hpp>  
Captal foundation contains a encoding module, it defines a set of classes and functions to perform encoding conversion between, most time, different Unicode standard. 

## Encoding concept

Encodings are represented by type that defines a specific set of static members, the concept is defined as:
```cpp
template<typename T>
concept encoding = requires(typename T::char_type* it, codepoint_t code)
{
    typename T::char_type;
    {T::decode(it, it, code)} -> std::convertible_to<typename T::char_type*>;
    {T::encode(code, it)} -> std::convertible_to<typename T::char_type*>;
    {T::next(it, it)} -> std::convertible_to<typename T::char_type*>;
    {T::count(it, it)} -> std::convertible_to<std::size_t>;
    {T::max_char_length()} noexcept -> std::convertible_to<std::size_t>;
};
```

`codepoint_t` is an alias of `char32_t`.  
This concept means that an encoding is a type, that defines a char_type and has 5 member functions: 
* `decode` converts the input text to a single Unicode codepoint. It takes a input range (pair of input iterators) that represent the text to decode and write the result in the last (output) parameter. It returns an iterator one past the last consumed input value.
* `encode` converts the input Unicode codepoint to its representation in the encoding. It takes a codepoint and an output iterator. It returns an iterator one past the last output value.
* `next` consume input until it reach the beginning of the next Unicode codepoint and returns an iterator to it.
* `count` counts the number of Unicode codepoints in the given sequence.
* `max_char_length` returns the maximum number of values used by the encoding to represent a codepoint (Example: 2 for UTF-16).

## Available encoding

This modules defines the following encoding: `cpt::utf8`, `cpt::utf16`, `cpt::utf32`, `cpt::narrow`, `cpt::wide` , `cpt::latin1`.
Their `decode`, `encode`, `next` and `count` works as you may think they do, but here is a table with their specific constants: 
| Encoding      | `char_type` | `max_char_length` | Note |
| :-----------: | :---------: | :---------------: | ---- | 
| `cpt::utf8`   | `char8_t`   | 4                 | Only support the valid 4 values codepoints, even if it theoretically support up to 6 values
| `cpt::utf16`  | `char16_t`  | 2                 | 
| `cpt::utf32`  | `char32_t`  | 1                 | UTF-32 are codepoints, this is an "identity" encoding
| `cpt::narrow` | `char`      | 4                 | **Same as `cpt::utf8`** except that it has `char` as `char_type`
| `cpt::wide`   | `wchar_t`   | 2 or 1            | Either the **same as `cpt::utf16` or `cpt::utf32`** (depending of the size of `wchar_t`) except that it has `wchar_t` as `char_type`
| `cpt::latin1` | `char`      | 1                 | Sometimes useful, codepoints outside the valid Latin-1 range are replaces by `'\0'`

## Char type to encoding

`char_encoding_t<T>` define a type for each 5 native char types:

| `T`        | `char_encoding_t<T>` |
| :--------: | :------------------: | 
| `char8_t`  | `cpt::utf8`          | 
| `char16_t` | `cpt::utf16`         | 
| `char32_t` | `cpt::utf32`         | 
| `char`     | `cpt::narrow`        | 
| `wchar_t`  | `cpt::wide`          |

## Helper functions

Most times, you will not use encodings directly because there are some helper functions and classes for that.

#### Conversion functions

There is 4 conversion functions: `cpt::convert<In, Out>(begin, end, output)`, `cpt::convert<In, Out>(string)`, `cpt::convert_to<Out>(begin, end, output)` and `cpt::convert_to<Out>(string)`.  

`cpt::convert` takes the two encodings as template parameters and takes either a pair of input iterators or a string (i.e. an input range). By default `cpt::convert<In, Out>(string)` returns a `std::basic_string<typename Out::char_type>`.  
`cpt::convert_to` does the same, except that `In` encoding is deduced using `cpt::char_encoding_t` as described above.
 
#### Transformation functions

There is 4 transformation functions: `cpt::to_lower<Encoding>(begin, end, output)`, `cpt::to_lower<Encoding>(string)`, `cpt::to_upper<Encoding>(begin, end, output)` and `cpt::to_upper<Encoding>(string)`.  They work the same as conversion functions, except that they transform characters to their upper or lower alternatives. Note that this functions support most Latin characters but not all (example: one exception is the German `ß` that is not handled).

## Decoding iterator

This module defines a specific iterator, `cpt::decoder_iterator` that can be used to examine a codepoint sequence without performing any memory allocation. You can construct a `cpt::decoder_iterator` directly with an encoding and a pair of iterator, or use on of `decode<Encoding>(begin, end)`, `decode<Encoding>(range)`.  
`cpt::decoder_iterator` defines `begin` and `end` functions, so it can be used on range-for loops. The `value_type` of this input iterator is `cpt::codepoint_t` which is a `char32_t`. Example `for(auto codepoint : cpt::decode<cpt::utf8>(string)) ...`.

# Enums operations

Defined in <captal_foundation/enum_operations.hpp>  

`cpt::foundation::enum_operations` namespace defines global `&`, `|`, `~`, `&=` and `|=` operators that is only defined if `cpt::enable_enum_operations<T>::value` is `true`. The namespace `cpt::foundation::enum_operations` must be imported with `using` to access the operators.  
The advantage of this technique, is that only enums that are designed to be used as bitfields support these operations.

# Optional ref

Defined in <captal_foundation/optional_ref.hpp>  

`cpt::foundation::optional_ref<T>` is an helper type that you will see as parameter in some functions. It is a copiable, non-mutable, potentially null reference. You have the `cpt::nullref` tag to construct a null `optional_ref`. `optional_ref` can be constructed with a `std::optional<T>`, in which case it will be either null or it will refer to the optional value. It has the following operators: `operator bool`, `operator value_type&`, unary `&`, unary `*`, `->` and has the following member functions: `has_value` and `value`.  
`cpt::foundation::[c]ref` functions construct an `optional_ref` (it is `std::[c]ref` equivalent).

# Version

Defined in <captal_foundation/version.hpp>  

`cpt::foundation::version` is a structure that contains `major` (`uint16_t`), `minor` (`uint16_t`) and `patch` (`uint32_t`). 
`cpt::version` is comparable. 
`cpt::pack_version` and `cpt::unpack_version` functions convert a version to a `uint64_t` and vice-versa.

# Stack allocator

Defined in <captal_foundation/stack_allocator.hpp>

TODO

# Utilities

Defined in <captal_foundation/utility.hpp>  

This file only defines one function `cpt::foundation::read_file<Container>(path)` that read the whole file and returns it in the specified container.

Defined in <captal_foundation/base.hpp> 

This file defines 3 functions `align_down(value, align)`, `align_up(value, align)` and `bswap(value)`. `bswap` is defined for all `uintX_t` and all enum classes with unsigned underlying type.
