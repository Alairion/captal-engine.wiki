# Captal basics

## API Architecture

### Modules 
All modules are organized and written the same way, their headers correspond to a set of features (for example [<tephra/synchronization.hpp>](https://github.com/Alairion/captal-engine/blob/master/tephra/src/tephra/synchronization.hpp) gives access to all synchronization primitives, they are multiple classes and functions defined in this file).  

### Captal foundation

The `cpt::foundation` inline namespace is accessible from all `tph`, `swl`, `apr` and `cpt` namespaces as long as you include one header of the corresponding module (example: `cpt::foundation::vec4f`, `cpt::vec4f`, `apr::vec4f`, `swl::vec4f` and `tph::vec4f` refer to the **same** type).

### External resource loading

All modules use the same 3 ways to load external resource (shader, image, audio files, whatever), either from a file (using a `std::filesystem::path`), from a memory source (using a `std::span<const std::uint8_t>`) or from a stream (using a `std::istream`).  
Example, `tph::shader` has (among others) the 3 following constructors:
```cpp
shader(renderer& renderer, shader_stage stage, const std::filesystem::path& file);
shader(renderer& renderer, shader_stage stage, std::span<const std::uint8_t> data);
shader(renderer& renderer, shader_stage stage, std::istream& stream);
```