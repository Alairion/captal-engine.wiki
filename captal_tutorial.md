# Captal tutorial

Captal is the game engine itself, it depends of the 4 other modules and you should read their respective tutorial before this one if you plan to use lower level features. Knowing how to use the 4 other modules is still not required, Captal defines higher level interface for most of them.

Since a game engine is a vast library, this tutorial can not cover all features in depth, but it will give global overview on how it works.

# Initialization

Defined in [`<captal/engine.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/engine.hpp)

`cpt::engine` is the main class for initialization and also the global context of the game engine. You have to create one engine to use most features of Captal even if some of them are standalone. The engine is simple to initialize, you need at least an application name and version, but you can also specify more precise parameters through the `cpt::system_parameters`, `cpt::audio_parameters` and `cpt::graphics_parameters` structures. If you need even more control you can also construct a `cpt::application` first, which regroup all 3 `xxx::application` of Apyre, Tephra and Swell, and then construct the engine with it.  
Anyway, for basic usage you will just construct it with the either the first or second way.

```cpp
const cpt::system_parameters system{};

const cpt::audio_parameters audio
{
    .channel_count = 2, //The number of channels, 2 is stereo.
    .frequency = 44100  //The frequency of the output stream.
};

const cpt::graphics_parameters graphics
{
    .options = tph::renderer_options::tiny_memory_heaps //The renderer options (c.f. tph::renderer_options)
};

cpt::engine engine{"my app", cpt::version{0, 1, 0}, system, audio, graphics};
```

Once the engine instance has been created, you can access it through `cpt::engine::[c]instance()` from anywhere.

### What does the engine contain

`cpt::engine` holds the global context of you game, which is composed of:
* a `cpt::application`, which is itself composed of a `apr::application`, a `swl::application` and a `tph::application`.
* a `swl::physical_device` and an associated `swl::stream` for audio playback.
* a `swl::audio_mixer` and an associated `swl::audio_pulser` for audio mixing.
* a `swl::listener` that is by default bound to the audio pulser.
* a `tph::physical_device` and an associated `tph::renderer` for GPU capabilities.
* a `cpt::memory_transfer_scheduler` for easier CPU-GPU memory transfer management.
* a `cpt::buffer_pool` for GPU accessible buffers suballocations (mainly UBOs)
* two `cpt::signal`, one for update ticking, and one for frame per second updates
* two `tph::shader` that serve as default vertex and fragment shader for render techniques.
* a `cpt::render_layout` the serve as default render layout for render techniques (it must match with the 2 default shaders).
* a `cpt::translator` for multilingual application support.
* a `cpt::font_engine` used internally by `cpt::font`s.
* a `std::mutex` for the GPU queue
* and some variables related to the game execution (frame time, FPS, frame id, frame rate limit).

### What does the engine do

The engine engine has very few member functions (apart from accessors). The only function you will always use is `engine.run()`, which is used as the main loop of your application:

```cpp
while(engine.run())
{
    //Your code
}
```

The run functions will update all frame info (frame time, frame id, FPS), make the thread sleep if the frame rate is too high relatively to the frame rate limit, it will also trigger the on update signal and it will poll the global events from the `apr::application` (the run function returns false when a `apr::quit_event` is received).

# Resources

Defined in [`<captal/asynchronous_resource.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/asynchronous_resource.hpp)

GPU resources in Captal derive from `cpt::asynchronous_resource` class, which does nothing else that giving all resources a base type which can be used to extend their lifetime. Extending their lifetime is done through `std::shared_ptr`, GPU resources are manipulated through shared pointers because they may be used across multiple frame by internal implementation (all GPU work is asynchronous, so when the CPU part of your program drops a resource, the GPU may still need it). GPU resources are not the only classes that are managed through shared pointers, render targets and windows are also managed this way. Here is a list of types managed through shared pointers: 
* `cpt::window` Note: it does not inherit from `cpt::asynchronous_resouce`
* `cpt::render_target` and its subclasses `cpt::render_window` and `cpt::render_texture`. Note: they do not inherit from `cpt::asynchronous_resouce`
* `cpt::render_layout` and `cpt::render_technique`
* `cpt::descriptor_set`
* `cpt::uniform_buffer` and `cpt::storage_buffer`
* `cpt::texture_ptr`

All the previous types defines an alias for shared and weak pointer, and also a `std::make_shared` wrapper (except `cpt::descriptor_set`, since it is allocated from a `cpt::descriptor_pool`). 
* `cpt::xxx_ptr` is a `std::shared_ptr<xxx>`
* `cpt::xxx_weak_ptr` is a `std::weak_ptr<xxx>`
* `cpt::make_xxx()` is a wrapper around `std::make_shared<xxx>()`, and for `cpt::make_texture` there are special overload that automatically upload data on the GPU for you.

# Memory management

In Captal CPU <-> GPU memory transfers are done through the `cpt::memory_transfer_scheduler` instance of the `cpt::engine`. This class is an helper for memory transfers, it holds thread local secondary command buffers, that are regrouped and submitted each time you call `cpt::engine::instance().submit_transfers()`. Most time you just need to call it once before presenting your render targets to ensure that the presentation use the updated data.  

# Rendering

Rendering in Captal is based on 3 concepts: render targets, renderables and views.  
Render targets define where to draw, views define how to draw, and renderables are what to draw. You need at least one render target, one view and one renderable to actually draw something.  
There is also 2 other concepts: render layouts and render techniques, but they are only needed for more advanced usages.

### Render targets

Defined in [`<captal/render_target.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/render_target.hpp)  
Defined in [`<captal/render_window.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/render_window.hpp)  
Defined in [`<captal/render_texture.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/render_texture.hpp)

`cpt::render_target` is a virtual pure base class for all render targets, it contains the render pass. It defines 3 virtual pure functions: `std::optional<frame_render_info> begin_render(begin_render_options options)`, `void present()` and `void wait()`. `begin_render` starts (or continue) the recording of a frame, while `present` actually send the work to the GPU. Presentation is asynchronous when possible. `wait` blocks the calling thread until all presentations are actually finished on the GPU.  

Captal has 2 render targets: `cpt::render_window` and `cpt::render_texture`. This render targets will render inside the specifies `cpt::window` or the `cpt::texture`s respectively, note that a `cpt::render_window` is not a `cpt::window` and a `cpt::render_texture` is not a `cpt::texture`, the target is an external object.

The `cpt::frame_render_info` structure contains a `tph::command_buffer` where the frame commands have to be recorded, a `cpt::signal` that will be triggered when the frame is presented (note: it won't be called if no call to `begin_render` or `wait` are performed, and also may be triggered multiple frames after the frame work has been actually done), a `cpt::asynchronous_resource_keeper` to extend the frame's objects lifetimes, and a `cpt::optional_ref` over a time signal that will be triggered along with the presentation signal to report the GPU frame time. For basic usage you won't need to use the member of this structure directly.

**Hard mode**: By default `begin_render` implementation should reuses the frame info of ended work to prevent command buffer reallocation each frame. That's why the function returns an optional, in case the render target can reuse an old frame info, it may return a null optional and resubmit the same work on presentation (and of course no user data will change).   
It means that if you need to change what is rendered in your target, you must specify `cpt::begin_render_options::reset` to force the render target to drop the old frame infos once their work is done. Here is a list of thing that requires a reset to be applied: 

* Change in rendered objects (add/remove renderables or views)
* Change of a binding (add, remove or mutation) in a renderable, a view or a user defined descriptor set
* Change of a push constant (add, remove or mutation) in a renderable, a view or a user defined push constant

That also means that you have to track by yourself when a reset is required.

**Easy mode**: Always specify `cpt::begin_render_options::reset` when you use a render target.

### Views

Defined in [`<captal/view.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/view.hpp)

`cpt::view` is an orthographic view (no perspective, yet), you have to bind the view through `view.bind(render_info)` to make it the active view of a render target. A view has a position, a size, a rotation, a viewport, a scissor, a set of shader bindings, a set of shader push constants...

### Renderables

Defined in [`<captal/renderable.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/view.hpp)

Renderables are any class that validates the concept `cpt::renderable` (which is literally a C++20 concept). The class `cpt::basic_renderable` is a class you can inherit from that fulfill the `cpt::renderable` concept, so it makes creating custom renderables way more easier. Renderables have a position, a rotation, a scale, a set of shader bindings, a set of shader push constants...

To use renderables you have to bind them to a view, then draw them, using `renderable.bind(render_info, view)` + `renderable.draw(render_info)` or the shortcut `renderable.draw(render_info, view)` that does both.

Here is a list of all classes in Captal that are renderables:
* `cpt::sprite`: a simple rectangle
* `cpt::polygon`: a convex shape
* `cpt::tileset`: a high level tileset
* `cpt::text`: a text generated from a `cpt::text_drawer`

### Render layouts

Defined in [`<captal/render_technique.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/view.hpp)

Render layouts define what resources, bindings and push constants, are passed to the shaders (it is a pipeline layout and an array of descriptor set layouts). It is also a descriptor set factory. Render layouts also provides default bindings.

Render layouts have at least 2 descriptor set layouts, one for view (set 0) and one for renderables (set 1), plus any number of user defined descriptor set layouts (set 2 + I). When you want a descriptor set, simply call `render_layout.make_set(layout_index)` to get a descriptor set suitable for the specified descriptor set layout. `make_set` is thread safe. 

The `cpt::engine` has a default render layout (it can be replaced by the user), this default layout has the following bindings:

Set            | Binding | Shader stages | Descriptor type | Notes
:------------: | :-----: | :-----------: | :-------------: | :---:
View (0)       | 0       | Vertex        | Uniform buffer  | Contains the view and projection matrices
Renderable (1) | 0       | Vertex        | Uniform buffer  | Contains the model matrix
Renderable (1) | 1       | Fragment      | Sampler2D       | Contains the texture sampler (diffuse/color) 

It has no push constants.  
The default render layout defines a default binding for set 1, binding 1 (the renderable texture), it is a plain white 1x1 texture that serve as a dummy texture (it enables plain color, untextured, shapes).

### Render Techniques

Defined in [`<captal/render_technique.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/view.hpp)

Render techniques define the shaders and pipeline options to use when rendering (it is a pipeline). The reason why render techniques and layouts are separated is because multiple techniques can use a single layout, and doing so enables views and renderables to share a single descriptor set for multiple techniques.

A render technique is necessary when creating a `cpt::view`.

### All together

Now that all concepts are explained, we just need to put them together, here is a example code that use most of this functions and classes:

```cpp
#include <captal/engine.hpp>
#include <captal/view.hpp>
#include <captal/renderable.hpp>

int main()
{
    //Initialize the engine
    cpt::engine engine{"captal_test", cpt::version{0, 1, 0}};

    //Create the window
    cpt::window_ptr window{cpt::make_window("Example", 640, 480)};

    //Create the render window that targets our window. 
    //The default video mode is basically double buffering + VSync.
    cpt::render_window_ptr target{cpt::make_render_window(window, cpt::video_mode{})};

    //Create a view on our render window.
    //It will use the default engine render layout, 
    //and it will create the default render technique that uses the default engine's shaders
    //It is basically all defaults :)
    cpt::view view{target};

    //"fit" is an helper functions that set the view size, viewport and scissor 
    //to the dimension of the window or texture.
    view.fit(window);

    //A 40x40px sprite, could have been any renderable
    cpt::sprite sprite{40, 40, cpt::colors::dodgerblue};
    //Center the sprite
    sprite.move_to(cpt::vec3f{300.0f, 220.0f, 0.0f});

    //We need to ensure that our object are up to date on the GPU
    cpt::memory_transfer_info transfer_info{cpt::engine::instance().begin_transfer()};

    //cpt::view and cpt::basic_renderable have an helper function "upload" 
    //that record everything that is needed for you.
    view.upload(transfer_info);
    sprite.upload(transfer_info);

    //Perform the transfer for real.
    cpt::engine::instance().submit_transfers();

    //We need to close the window manually, the close event just tell us that 
    //the user want to close it, not that the window has been actually closed.
    window->on_close().connect([](cpt::window& window, const apr::window_event&)
    {
        window.close();
    });

    //The main loop, once the window will be closed a quit event will be generated
    //so the engine will return false
    while(cpt::engine::instance().run())
    {
        //Tell the window to poll all events and send them through signals
        window->dispatch_events();

        //Here we do our rendering, since we never change anything in our scene,
        //we never use `cpt::begin_render_options::reset`
        auto render_info{target->begin_render(cpt::begin_render_options::none)};
        if(render_info)
        {
            //Bind the view, only one view can be bound at a time for each render target.
            view.bind(*render_info);

            //Bind and draw the sprite, the view must be specified again because 
            //the renderable needs
            sprite.draw(*render_info, view);
        }

        //Actually send the work to the GPU
        //Since it is a window, it also actually present the next swapchain image to the screen.
        target->present();
    }
}
```

As you can see, there is no render layout or render technique in this code, because there are a lot of defaults that are generally enough for simple rendering.

# Textures and GPU buffers

`cpt::texture`, `cpt::uniform_buffer` and, for more advanced rendering, `cpt::storage_buffer` are the 3 common GPU resources you will use. All these types inherit from `cpt::asynchronous_resource`.

### Textures

Defined in [`<captal/texture.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/texture.hpp)

Well you know what a texture is. `cpt::texture` contains both a `tph::texture`, a `tph::texture_view` and a `tph::sampler`. The underlying `tph::texture` is constructed by forwarding the argument to its constructor, while the `tph::texture_view` and the `tph::sampler` is constructed from the texture and the parameters of the `cpt::texture` constructor. You have 4 constructors:
* `texture(Args&&... args)`: construct a texture with the default texture view and the default sampler
* `texture(const tph::sampler_info& sampler, Args&&... args)`: construct a texture with the default texture view and a custom sampler
* `texture(const tph::component_mapping& mapping, Args&&... args)`: construct a texture with the custom texture view and the default sampler
* `texture(const tph::sampler_info& sampler, const tph::component_mapping& mapping, Args&&... args)`: construct a texture with the custom texture view and a custom sampler

In all cases the `tph::texture` is constructed as-if by calling `tph::texture{cpt::engine::instance().renderer(), std::forward<Args>(args)...}`.

You should never use this constructors directly since texture should be used through `std::shared_ptr`.  
The function `cpt::make_texture` will do a make_shared for you, but also has 5 overloads that initialize the texture with actual content (`cpt::texture` constructors construct an "empty" texture). These overloads are: 

* `make_texture(std::filesystem::path file, tph::sampler_info sampling = {}, color_space space = color_space::srgb)`
* `make_texture(std::span<const std::uint8_t> data, tph::sampler_info sampling = {}, color_space space = color_space::srgb)`
* `make_texture(std::istream& stream, tph::sampler_info sampling = {}, color_space space = color_space::srgb)`
* `make_texture(std::uint32_t width, std::uint32_t height, const std::uint8_t* rgba, tph::sampler_info sampling = {}, color_space space = color_space::srgb`
* `make_texture(tph::image&& image, tph::sampler_info sampling = {}, color_space space = color_space::srgb)`

These functions will upload the data on the GPU once the texture is created. The source can be freed right after the function, it will be used to create a `tph::image` that will be the source of the memory transfer. The last overload take ownership of the image.  
This functions only works for R8G8B8A8 images, and the last parameter, the color space, change the texture format used. With `cpt::color_space::linear` the functions use the `tph::texture_format::r8g8b8a8_unorm` texture format and with `cpt::color_space::srgb` the functions use the `tph::texture_format::r8g8b8a8_srgb` texture format. By default it uses srgb since color images, such as diffuse maps, must be in a srgb format to be displayed with the right colors. Linear color space is for textures that hold data, such as normal maps.

### Uniform buffers

Defined in [`<captal/uniform_buffer.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/uniform_buffer.hpp)

`cpt::uniform_buffer`s are suballocated from the `cpt::buffer_pool` of the `cpt::engine`. It means that you can have small sized buffers without to much overhead.  
**Even if it is called `cpt::uniform_buffer` it can actually holds vertex and index buffers**. That's what `cpt::basic_renderable` uses to store the geometry and the model matrix in a single buffer.

`cpt::uniform_buffer` stores its data in "parts", each part can be used as a single uniform/vertex/index buffer (i.e. each part can be bound independently), but most times you will use uniform buffers with only one part.  

This example is how `cpt::basic_renderable` builds its buffer for both the model uniform, the vertex buffer and the optional index buffer:

```cpp
//No index buffer version
basic_renderable::basic_renderable(std::uint32_t vertex_count, std::uint32_t uniform_index)
{
    const std::array<cpt::buffer_part, 2> parts
    {
        {cpt::buffer_part_type::uniform, sizeof(cpt::mat4f)},
        {cpt::buffer_part_type::vertex, vertex_count * sizeof(cpt::vertex)}
    };

    cpt::uniform_buffer_ptr buffer{cpt::make_uniform_buffer(parts)};
}

//With index buffer version
basic_renderable::basic_renderable(std::uint32_t vertex_count, std::uint32_t index_count, std::uint32_t uniform_index)
{
    const std::array<cpt::buffer_part, 3> parts
    {
        {cpt::buffer_part_type::uniform, sizeof(cpt::basic_renderable::uniform_data)},
        {cpt::buffer_part_type::vertex, vertex_count * sizeof(cpt::vertex)},
        {cpt::buffer_part_type::index, index_count * sizeof(std::uint32_t)}
    };

    cpt::uniform_buffer_ptr buffer{cpt::make_uniform_buffer(parts)};
}
```

The uniform buffer (that holds the model matrix) is placed first because it may have bigger alignment requirements that the vertex and index buffer (they have almost no requirements on alignment) so memory may saved by doing so.

`cpt::uniform_buffer` also provide an easy way to update the data on the GPU.  
The uniform buffer (in fact, it is the buffer pool) holds a permanently mapped buffer for CPU-side data and a device only buffer for GPU-side data.  
The `get<T>(index)` function returns a `T&` (there is a const version too), that is the reinterpretation of the buffer part data. Each part of your buffers should something you can represent with a single type: a float, a matrix, a structure, an array of fixed size...
For example, `cpt::view` uses this structure in it uniform buffer: 

```cpp
struct uniform_data
{
    cpt::mat4f view{};
    cpt::mat4f projection{};
};
```

And then uses `uniform_data& data{buffer->get<uniform_data>(0)};` to manipulate it.

Once you have modified the local data, you need to call `buffer->upload()` (or `buffer->upload(index)` to upload a specific part) to mark the buffer to be uploaded. It does nothing until the whole buffer pool is uploaded (it is automatically done by `cpt::engine::submit_transfers()), all buffers belonging to a single heap (default heap size is 1Mio) inside the pool will be uploaded at once making it more efficient. 

### Storage buffers

Defined in [`<captal/storage_buffer.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/storage_buffer.hpp)

Storage buffer is just a wrapper around a `tph::buffer`, just give it a size and the usages you want. You don't need to specify the `tph::buffer_usage::storage | tph::buffer_usage::device_only` flags, they are always specified. Use `get_buffer` to get the `tph::buffer`.

### Binding

Defined in [`<captal/binding.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/binding.hpp)
 
`cpt::binding` is an alias of `std::variant<cpt::texture_ptr, cpt::uniform_buffer_ptr, cpt::storage_buffer_ptr, cpt::uniform_buffer_part>`, it is used by `cpt::view` and `cpt::renderable` to represent resources that you use in shaders. `cpt::uniform_buffer_part` is a simple structure composed of a `cpt::uniform_buffer_ptr` and a `std::uint32_t` that specify the part index.  

The `get_binding_resource(binding)` function returns the `cpt::asynchronous_resource_ptr` of the active member, while `get_binding_type(binding)` returns the index as a `cpt::binding_type` enum value.  

The `tph::descriptor_write make_descriptor_write(set, binding_index, binding)` creates a `tph::descriptor_write` for the active member of the binding, it can be useful for custom descriptor set.

# Audio

Defined in [`<captal/sound.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/storage_buffer.hpp)

Audio in Captal is just a simplified version of audio in Swell. The `cpt::engine` holds a mixer, a pulser and a listener. All you need is to create `cpt::sound`s and configure them. `cpt::sound`s offer the same functionalities as `swl::sound`s except that they are automatically bound to the engine mixer. Here is an example:

```cpp
#include <captal/engine.hpp>
#include <captal/sound.hpp>

#include <swell/sound_file.hpp>

int main()
{
    //Initialize the engine
    cpt::engine engine{"captal_test", cpt::version{0, 1, 0}};

    //Use the constructor that takes a `std::filesystem::path`
    //It will calls `swl::open_file(path)` internally to build the audio reader.
    cpt::sound sound{u8"my_sound.ogg"};
    //Play the sound
    sound.play();
    //You can use other functions, like enable_spacialization, set_volume, move_to...

    //Wait a few seconds
    std::this_thread::sleep_for(std::chrono::seconds{5});
}
```

# Text rendering

As I said in the renderable chapter, Captal has a text renderable: `cpt::text`. But before getting you text you need to setup a font (or multiple ones for other text styles) and a text drawer.

### Fonts

Defined in [`<captal/font.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/font.hpp)

`cpt::font` is the class that represents a single font face. A font is loaded from a font file (ttf, ttc, otf, ...). The font class itself will probably be useless for most users, you just need to load them and feed the text drawer with them.  

Font has a size in pixel you specify at construction, you can change it at any time by calling `resize(size)`. Another feature is the function `has(codepoint)` that returns `true` if the font has a glyph for the specified codepoint. You can get a list of information on the font using `info()` that returns a `cpt::font_info`.  

`cpt::font` has 3 loading functions: 
* `std::optional<glyph> load_no_render(codepoint_t codepoint, bool embolden = false, float outline = 0.0f, float lean = 0.0f, float shift = 0.0f)`
* `std::optional<glyph> load_render(codepoint_t codepoint, glyph_format format, bool embolden = false, float outline = 0.0f, float lean = 0.0f, float shift = 0.0f)`
* `std::optional<glyph> load(codepoint_t codepoint, glyph_format format, bool embolden = false, float outline = 0.0f, float lean = 0.0f, float shift = 0.0f)` 

There are the same functions, except that `load_no_render` does not generates the glyph image data, it only computes its metrics and `load_render` only generates the glyph image data but does not compute its metrics. Of course, `load` does both. The additional parameters of these functions are used to generate transformations: 
* if embolden is `true` the font will generates a bold glyph from a regular one
* if `outline > 0` the font will generates an outline of the glyph instead of the glyph itself
* if `lean > 0` it will lean the glyph, which is useful to generate "italic" version of the glyph from a regular version
* if `shift > 0` it will shift horizontally the glyph to perform subpixel adjustment (c.f. text drawer)

### Text drawer

Defined in [`<captal/text.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/text.hpp)

`cpt::text`s are generated from a `cpt::text_drawer`. `cpt::text` is a simple renderable, you can change its whole color using `set_color()`, and get its bounds (in pixels) using `get_bounds()` or `width()` and `height()`.  

`cpt::text_drawer` is, as its name implies, a class that will draw texts and give them to you. Using a text drawer is pretty easy, it's a brunch of configuration, and after that, you just need to call `draw(string)` or `bounds(string)`.  

A text drawer is constructed from a `cpt::font_set`. It has few others optional arguments: a combination of `cpt::text_drawer_options` flags, a `cpt::glyph_format` (either gray or color), and a `tph::sampler_options` for the font atlas.  
While the options can be changed at any time, the font set, the glyph format and sampler options can not be changed later.  

#### Configuration

Here is a list of what you can configure prior to render text:

| Property | Function | Default value | Notes
| :------: | :------: | :-----------: | :----:
| Fallback | `set_fallback` | `'?'` | The fallback is the character used when trying to render a glyph that is not supported by the font. If the fallback itself is not supported by the font, text rendering may fail.
| Options | `set_options` | Given at construction | Options affect text rendering. `no_kerning` disable kerning.
| Subpixel adjustment | `set_adjustment` | x2 | See below
| Lines Subpixel adjustment | `set_line_adjustment` | x1 | Same as above, but for underlines and strikeouts
| Style | `set_style` | regular | Defines which style to use when drawing text. The drawer can emulate other font styles from a regular font, and italic bold can be emulated from both a regular, an italic or a bold font.
| Color | `set_color` | white | The text color.
| Outline color | `set_outline_color` | black | The text outline color.
| Underline color | `set_underline_color` | black | The text underline color.
| Alignment | `set_align` | left | Available aligns are: left, right, center and justify.
| Outline | `set_outline` | 0.0f | Defines the outline thickness, it can be non integral.
| Fonts size | `resize` | Font specific | Set the size of all fonts at once.

#### Usage

Once you have configured you drawer, you only have 3 other functions to know: `draw`, `bounds` and `upload`.

`draw(string, line_width = std::numeric_limits<std::uint32_t>::max())` is the function that generates `cpt::text`s. Usage is pretty straightforward, with the line width you can get automatic line breaking, you are guaranteed that the text width will never excess `line_width` pixels. For justify alignment, the line width is entirely filled before line breaking, if possible. To perform manual line breaking, use `'\n'` and no other control characters (carriage return is not handled). After any call to `draw`, you must call `upload` before rendering any text that has been generated by this drawer (it is because the font atlas must be updated).

`bounds(string, line_width)` does not generates any text, it just compute the bounds of the text. Basically `bounds(string, line_width) == draw(string, line_width).bounds()` but in a more memory efficient way. You don't need to call `upload` after a call to `bounds`.

`upload` actualize the font atlas, it must be called after any call to `draw` and before any presentation that uses a text generated from this drawer.

# Physics

Defined in [`<captal/physics.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/physics.hpp)

The physics module in Captal is basically a Chipmunk2D wrapper, so you can use [Chipmunk's doc](https://chipmunk-physics.net/release/ChipmunkLatest-Docs). What is different is that, of course, all classes manage the memory automatically, callback functions can be any callable not just raw function pointers, and that it uses lower_case instead of CamelCase.

Create a `cpt::physical_world`, then construct some `cpt::physical_body`(ies) into this world, then construct some `cpt::physical_shapes` for the bodies. The use the `world.update(time)` to perform the simulation.

Otherwise it is a pretty standard physics engine. (I will do some more docs, like, in the future, somewhere between now and 2025)

# ECS

Defined in [`<entt/registry.hpp>`](https://github.com/skypjack/entt/blob/master/src/entt/entity/registry.hpp)

As you can see from the header, Captal does not provide an ECS implementation, because Entt is great and I like it. Entt is a public part of Captal, so you don't need to install it yourself.  

However, Captal does provide some prebuilt, ready-to-use, components and systems (all systems are free functions). All components and systems are provided in an header-only part of Captal, the repertories `<captal/components/*.hpp>` and `<captal/systems/*.hpp>`.

### Components

All components are defined in the `cpt::components` namespace.

#### Node

Defined in [`<captal/components/node.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/components/node.hpp)

The `cpt::components::node` is a simple class that hold information about position and transformation (origin, scale and rotation).  
`cpt::components::node` has functions for mutating those information (`move_to`, `move`, `set_origin`, `move_origin`, `set_scale`, `scale`, `set_rotation` and `rotate`), and getting them (`position`, `origin`, `real_position`, `scale`, `rotation`).

#### Drawable, audio emitter, camera, controller and rigid body

Defined in [`<captal/components/drawable.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/components/drawable.hpp)  
Defined in [`<captal/components/audio_emitter.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/components/audio_emitter.hpp)  
Defined in [`<captal/components/camera.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/components/camera.hpp)  
Defined in [`<captal/components/controller.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/components/controller.hpp)  
Defined in [`<captal/components/rigid_body.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/components/rigid_body.hpp)  

All these types share a common part, they are optional-like containers of a Captal type.

* `cpt::components::drawable` is a variant-like class that can hold any type that fulfill the renderable concept. The list of possible types must be specified at compile time, by default all renderables of Captal are always specified. With `using my_drawable = cpt::components::define_drawable<Types...>;` you can create a drawable that support also user defined renderables.  
* `cpt::components::audio_emitter` holds a `cpt::sound`.  
* `cpt::components::camera` holds a `cpt::view`.
* `cpt::components::controller` holds a kinetic `cpt::physical_body` and is also a container of `cpt::physical_constraint`s (bound to the body and another external body).
* `cpt::components::rigid_body` holds a `cpt::physical_body` and is also a container of `cpt::physical_shape`s (bound to the body).

All these classes share a common interface:
* `attach(args...)`: construct in-place the attachment
* `detach()`: destroy the attachment
* `attachment()`: return a reference over the attachment
* `has_attachment()`: return `true` if there is an attachment
* `swap(other)`: swap attachment with another instance
* `operator bool()`: same as `has_attachment()`
* `operator*()`: same as `attachment()`
* `operator->()`: same as `attachment()`

Specific to `cpt::components::drawable`:
* `get<T>()`: get a reference on the active renderable alternative
* `apply(func)`: visit the underlying variant (equivalent to `std::visit(func, x.attachment())`

Specific to `cpt::components::controller`:
* `attach_constraint(tag, body, args...)`: emplace a `cpt::physical_constraint`. The construction is done as if by calling `emplace_back(tag, attachment(), body, args...)`
* `detach_constraint(it)`: remove a constraint from the controller
* `detach_constraints()`: remove all constraints from the controller

Specific to `cpt::components::rigid_body`:
* `attach_shape(args...)`: emplace a `cpt::physical_shape`. The construction is done as if by calling `emplace_back(attachment(), args...)`
* `detach_shape(it)`: remove a shape from the rigid body
* `detach_shapes()`: remove all shapes from the rigid body

Specific to both `cpt::components::rigid_body` and `cpt::components::controller`:
* Most of `std::vector` interface: `[c][r]begin`, `[c][r]end`, capacity and size related functions, `operator[]`, `front`, `back` and `data`.

#### Listener 

Defined in [`<captal/components/listener.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/components/listener.hpp) 

`cpt::components::listener` specifies which entity is the listener, the audio system (see below) uses the listener's node to move the engine listener. The listener's direction is not changed.  
You should have only one listener per application.

#### Draw index 

Defined in [`<captal/components/draw_index.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/components/draw_index.hpp) 

`cpt::components::draw_index` contains a single `std::uint32_t` "index" that specifies its draw priority: the higher the index, the topmost the draw position. The `index_sorting` system uses this to sort the drawables of the registry.

### Systems

#### Audio

Defined in [`<captal/systems/audio.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/systems/audio.hpp) 

`cpt::systems::audio(registry)` is a simple function that moves the engine's listener depending on the `cpt::components::node` of the `cpt::components::listener`. It also update all the `cpt::components::audio_emitter`s' sound position based on their `cpt::components::node`.

#### Frame

Defined in [`<captal/systems/frame.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/systems/frame.hpp) 

`cpt::systems::end_frame(registry)` clear all updated nodes. It is an implementation details that you should call at the end of your game loop if you use the `cpt::systems::render(registry, options)` function.

#### Physics

Defined in [`<captal/systems/physics.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/systems/physics.hpp) 

`cpt::systems::physics(registry)` and `cpt::systems::physics_floored(registry)` update the `cpt::components::node`'s position and rotation of all `cpt::components::rigid_body`.  
The only difference between `cpt::systems::physics(registry)` and `cpt::systems::physics_floored(registry)` is that the second one will floor the positions values, this can prevent rendering artifacts (a primitive that falls precisely on a half pixel will generally get distorted).

#### Render

Defined in [`<captal/systems/render.hpp>`](https://github.com/Alairion/captal-engine/blob/master/captal/src/captal/systems/render.hpp) 

`cpt::systems::render<Drawable = cpt::components::drawable>(registry, options = cpt::begin_render_options::none)` updates the `cpt::components::node`'s position of all `cpt::components::drawable` and all `cpt::components::camera`. Then for each `cpt::components::camera`, begin rendering with specify options to the camera's target and then draw all drawables of the registry to this target with the camera's view.

#### Usage

A typical main loop looks like this (from main [Captal example](https://github.com/Alairion/captal-engine/blob/master/captal/main.cpp))

```cpp
    //The game engine will return true if there is at least one window opened.
    //Run function will update all windows created within the engine and process their events.
    //It also trigger on_update (each frame) and frame_per_second_update_signal (each second).
    //It also keeps track of the elapsed time within two call of run().
    //This function is usually be used for the main loop of your game.
    while(cpt::engine::instance().run())
    {
        //Process window events
        window->dispatch_events();

        //Physics system will update objects' nodes based on value given by the physical world.
        //Will call this system first so other systems will have the newest positions data.
        cpt::systems::physics(world);

        //Audio systems will update objects' and listener's position withing the audio world.
        cpt::systems::audio(world);

        //Render system will update all views within the world,
        //and draw all drawable items to all render targets associated to the views,
        //if the target effectively returns .
        cpt::systems::render(world);

        //Before executing work on the GPU, we first need to execute memory transfers that occured during the frame
        cpt::engine::instance().submit_transfers();

        //Submit rendering work to the GPU.
        target->present();

        //End frame system marks the end of the current frame.
        //It will reset some states within the world to prepare it for a new frame.
        cpt::systems::end_frame(world);
    }
```

# Signals and slots

# Translation helpers

# Tiled support

# State stacks

# Zlib wrapper

