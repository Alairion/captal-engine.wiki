# Captal basics

## API Architecture

All modules are organized and written the same way, their headers correspond to a set of features (for example [<tephra/synchronization.hpp>](https://github.com/Alairion/captal-engine/blob/master/tephra/src/tephra/synchronization.hpp) gives access to all synchronization primitives, they are multiple classes and functions defined in this file).  
The `cpt::foundation` inline namespace is accessible from all `tph`, `swl`, `apr` and `cpt` namespaces as long as you include one header of the corresponding module (example: `cpt::foundation::vec4f`, `cpt::vec4f`, `apr::vec4f`, `swl::vec4f` and `tph::vec4f` refer to the **same** type).

## 