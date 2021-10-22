# Captal tutorial

Captal is the game engine itself, it depends of the 4 other modules and you should read their respective tutorial before this one if you plan to use lower level features. Knowing how to use the 4 other modules is still not required, Captal defines higher level interface for most of them.

Since a game engine is a vast library, this tutorial can not cover all features in depth, but it will give global tips to use it.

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

# Render windows


