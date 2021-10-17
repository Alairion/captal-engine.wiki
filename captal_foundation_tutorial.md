# Captal foundation tutorial

## Maths

Defined in <captal_foundation/math.hpp>  
Captal foundation contains a math module, it defines vectors and matrix and common functions to manipulate them.  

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

## Matrix



