# Tephra tutorial

Tephra share almost everything with Vulkan, most Vulkan handles have an equivalent Tephra class.  
Unlike Vulkan, in Tephra all memory allocations, both CPU and GPU allocations, are automatic and managed through RAII.  
All Vulkan commands (`VkCmdXXX`) have an equivalent in Tephra (`tph::cmd::xxx`), same goes for a lot of "info" structures used to construct objects.  
Initialization is one of the most simplified thing in Tephra (compared to Vulkan), and combined with all other simplifications, you can get a hello triangle in about 100 lines of code (instead of about 1000 lines).

# Vulkan compatibility

`tph::underlying_cast<VkHandleType>(object)`

# Initialization

There are 3 classes to perform the initialization: `tph::application` (contains the Vulkan instance), `tph::physical_device` and `tph::renderer` (the Vulkan device and memory allocator).

The `tph::application` is constructed with a `std::string` corresponding to the application name, a `tph::version` an application version, and optionally an OR combination of `tph::application_layer` values and an OR combination of `tph::application_extension` values.  

Once you have your application you can enumerate the physical devices (`tph::application::enumerate_physical_devices` returns a span of `tph::physical_device`), or use `tph::application::default_physical_device` or `tph::application::select_physical_device`.  
`tph::physical_device` contains the feature, properties, limits, memory properties (...) of the device.



```cpp
tph::application application{"My app", tph::version{1, 0, 0}, tph::application_layer::validation, tph::application_extension::surface};
```