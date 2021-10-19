# Tephra tutorial

Tephra share almost everything with Vulkan, most Vulkan handles have an equivalent Tephra class.  
Unlike Vulkan, in Tephra all memory allocations, both CPU and GPU allocations, are automatic and managed through RAII.  
All Vulkan commands (`VkCmdXxx`) have an equivalent in Tephra (`tph::cmd::xxx`), same goes for a lot of "info" structures used to construct objects.  
Initialization is one of the most simplified thing in Tephra (compared to Vulkan), and combined with all other simplifications, you can get a hello triangle in about 100 lines of code (instead of about 1000 lines).

# Vulkan compatibility

#### The `tph::vulkan` namespace

The `tph::vulkan` namespace contains, among other things, RAII capsules for Vulkan's handles. The capsules have the same name (but lower_cased) as the Vulkan's handles (example: `VkCommandBuffer` -> `tph::vulkan::command_buffer`). The capsules store a handle but also what is required to release them (most times a `VkDevice` or a `VkInstance`, but for command buffers also a `VkCommandPool`, ...).   
Here is a table with all capsules and what they store:

| Capsule                              | Vulkan handle              | Additionnal Content |
| :----------------------------------: | :------------------------: | :-----------------: |
| `tph::vulkan::instance`              | `VkInstance`               | None       |
| `tph::vulkan::device`                | `VkDevice`                 | None       |
| `tph::vulkan::device_memory`         | `VkDeviceMemory`           | `VkDevice` |
| `tph::vulkan::buffer`                | `VkBuffer`                 | `VkDevice` |
| `tph::vulkan::buffer_view`           | `VkBufferView`             | `VkDevice` |
| `tph::vulkan::image`                 | `VkImage`                  | `VkDevice` |
| `tph::vulkan::image_view`            | `VkImageView`              | `VkDevice` |
| `tph::vulkan::sampler`               | `VkSampler`                | `VkDevice` |
| `tph::vulkan::framebuffer`           | `VkFramebuffer`            | `VkDevice` |
| `tph::vulkan::shader`                | `VkShaderModule`           | `VkDevice` |
| `tph::vulkan::semaphore`             | `VkSemaphore`              | `VkDevice` |
| `tph::vulkan::fence`                 | `VkFence`                  | `VkDevice` |
| `tph::vulkan::event`                 | `VkEvent`                  | `VkDevice` |
| `tph::vulkan::command_pool`          | `VkCommandPool`            | `VkDevice` |
| `tph::vulkan::command_buffer`        | `VkCommandBuffer`          | `VkDevice` + `VkCommandPool` |
| `tph::vulkan::descriptor_set_layout` | `VkDescriptorSetLayout`    | `VkDevice` |
| `tph::vulkan::descriptor_pool`       | `VkDescriptorPool`         | `VkDevice` |
| `tph::vulkan::descriptor_set`        | `VkDescriptorSet`          | `VkDevice` |
| `tph::vulkan::pipeline_layout`       | `VkPipelineLayout`         | `VkDevice` |
| `tph::vulkan::render_pass`           | `VkRenderPass`             | `VkDevice` |
| `tph::vulkan::pipeline`              | `VkPipeline`               | `VkDevice` |
| `tph::vulkan::pipeline_cache`        | `VkDevice`                 | `VkDevice` |
| `tph::vulkan::query_pool`            | `VkQueryPool`              | `VkDevice` |
| `tph::vulkan::debug_messenger`       | `VkDebugUtilsMessengerEXT` | `VkDevice` |
| `tph::vulkan::surface`               | `VkSurfaceKHR`             | `VkInstance` |
| `tph::vulkan::swapchain`             | `VkSwapchainKHR`           | `VkDevice` |

#### Underlying cast and constructors

Tephra has a strong Vulkan compatibility, most Tephra's classes have a Vulkan equivalent. Because of that, the function `tph::underlying_cast<VkHandleType>(object)` grant access to the underlying Vulkan's handles of Tephra's classes, and most Tephra's classes can be constructed from Vulkan's handles.  
Here is a table with all possible `tph::underlying_cast`:

| Tephra class                 | Underlying handles                             |
| :--------------------------: | :--------------------------------------------: |
| `tph::application`           | `VkInstance`                                   |
| `tph::physical_device`       | `VkPhysicalDevice`                             |
| `tph::renderer`              | `VkPhysicalDevice`, `VkDevice`, `VkQueue`*     |
| `tph::buffer`                | `VkDevice`, `VkBuffer`                         |
| `tph::command_pool`          | `VkDevice`, `VkCommandPool`                    |
| `tph::command_buffer`        | `VkDevice`, `VkCommandPool`, `VkCommandBuffer` |
| `tph::descriptor_set_layout` | `VkDevice`, `VkDescriptorSetLayout`            |
| `tph::descriptor_pool`       | `VkDevice`, `VkDescriptorPool`                 |
| `tph::descriptor_set`        | `VkDevice`, `VkDescriptorSet`                  |
| `tph::image`                 | `VkDevice`, `VkBuffer`                         |
| `tph::pipeline_layout`       | `VkDevice`, `VkPipelineLayout`                 |
| `tph::pipeline_cache`        | `VkDevice`, `VkPipelineCache`                  |
| `tph::pipeline`              | `VkDevice`, `VkPipeline`                       |
| `tph::query_pool`            | `VkDevice`, `VkQueryPool`                      |
| `tph::framebuffer`           | `VkDevice`, `VkFramebuffer`                    |
| `tph::render_pass`           | `VkDevice`, `VkRenderPass`                     |
| `tph::shader`                | `VkDevice`, `VkShaderModule`                   |
| `tph::texture`               | `VkDevice`, `VkImage`                          |
| `tph::texture_view`          | `VkDevice`, `VkImageView`                      |
| `tph::sampler`               | `VkDevice`, `VkSampler`                        |
| `tph::semaphore`             | `VkDevice`, `VkSemaphore`                      |
| `tph::fence`                 | `VkDevice`, `VkFence`                          |
| `tph::event`                 | `VkDevice`, `VkEvent`                          |
| `tph::debug_messenger`       | `VkDevice`, `VkDebugUtilsMessengerEXT`         |
| `tph::surface`               | `VkInstance`, `VkSurfaceKHR`                   |
| `tph::swapchain`             | `VkDevice`, `VkSwapchainKHR`                   |

\* `tph::renderer` underlying cast to `VkQueue` has a second parameter (a `tph::queue` enum value) unlike other casts. 

For constructor of Tephra's classes, it depends on the requirements of the class. A `tph::texture` requires 11 parameters to be constructed from an external handle, while a `tph::surface` requires 1 parameter, the `tph::vulkan::surface` capsule.

# Initialization

There are 3 classes to perform the initialization: `tph::application` (contains the Vulkan instance), `tph::physical_device` and `tph::renderer` (the Vulkan device, Vulkan queues and memory allocator).

The `tph::application` is constructed with a `std::string` corresponding to the application name, a `tph::version` an application version, and optionally an OR combination of `tph::application_layer` values and an OR combination of `tph::application_extension` values.  

Once you have your application you can enumerate the physical devices (`tph::application::enumerate_physical_devices` returns a span of `tph::physical_device`), or use `tph::application::default_physical_device` or `tph::application::select_physical_device` to get a suitable one more easily.  
`tph::physical_device` contains the feature, properties, limits, memory properties (and so on) of the device.

Once you have an application and a physical device, you can create your renderer.

```cpp
tph::application application{"My app", tph::version{1, 0, 0}, tph::application_layer::none, tph::application_extension::surface};

//The extensions/layers may not be available, to check if they are correctly initialized, use application.enabled_layers() and application.enabled_extensions()
if(application.enabled_extensions() != tph::application_extension::surface)
    ;//error/fallback

//Get the default GPU
const tph::physical_device& device{application.default_physical_device()}; 
    
//Create your renderer
tph::renderer renderer{device /*, layers, extensions, features, options*/};

//And now you can do your GPU things as you would do it with Vulkan
```
