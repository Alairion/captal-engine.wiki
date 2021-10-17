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
