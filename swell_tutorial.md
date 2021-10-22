# Swell tutorial

Swell is a audio mixing and audio playback library. The library is split in two parts: the "offline" audio mixer and audio file decoders and the "online" audio playback.

# Initialization

Defined in [<swell/application.hpp>](https://github.com/Alairion/captal-engine/blob/master/swell/src/swell/application.hpp)

The online part of the library requires a `swl::application` instance. The `swl::application` has a single default constructor:

```cpp
swl::application application{};
```

Once you have your application, you can enumerate the available physical device with `application.enumerate_physical_devices()`, the device has a list of properties, like the sample rate, the number of channels... You can also get the user's default output device with `application.default_output_device()`

# Streams

Defined in [<swell/stream.hpp>](https://github.com/Alairion/captal-engine/blob/master/swell/src/swell/stream.hpp)

`swl::stream` is the class you use for audio playback (and recording). You need to specify the application, a physical device of the corresponding type (input, output), the stream info (sample format, channel count, sample rate and desired latency), and the callback. Output callback must be a callable with `stream_callback_result(std::size_t frame_count, void* samples, seconds time, stream_callback_flags flags)` signature. The callback will be called asynchronously by another thread and must supply `frame_count * channel_count` samples in the good format in a small amount of time. The time parameter is a clock you can use to synchronize the stream with audio decoding.

```cpp
const swl::physical_device& device{application.default_output_device()};

const swl::stream_info info
{
    .format        = swl::sample_format::float32,
    .channel_count = 2,
    .sample_rate   = 44100,
    .latency       = device.default_low_output_latency()
};

swl::stream stream{application, device, info, your_data_callback};
```

The latency and sample rate of the stream may differ from the one you gave, you can check the actual values with `stream.info()`.   

You can check if an audio format is supported with `swl::is_input_format_supported(application, device, info)` before creating a stream.

# Sound readers

Defined in [<swell/sound_reader.hpp>](https://github.com/Alairion/captal-engine/blob/master/swell/src/swell/sound_reader.hpp)
Defined in [<swell/wave.hpp>](https://github.com/Alairion/captal-engine/blob/master/swell/src/swell/wave.hpp)
Defined in [<swell/ogg.hpp>](https://github.com/Alairion/captal-engine/blob/master/swell/src/swell/ogg.hpp)
Defined in [<swell/flac.hpp>](https://github.com/Alairion/captal-engine/blob/master/swell/src/swell/flac.hpp)
Defined in [<swell/sound_file.hpp>](https://github.com/Alairion/captal-engine/blob/master/swell/src/swell/sound_file.hpp)

`swl::sound_reader` is a pure virtual class that serves as a base class for all audio source. The files wave.hpp, ogg.hpp and flac.hpp define subclasses for the corresponding audio format (wave support only PCM).

The sound reader only have 3 virtual member functions: `read(output, frame_count)`, `seek(frame)` and `tell()`. These functions must be re-implemented by subclasses where applicable (seek and tell are optional). The sound reader also has an `info()` function that returns a `swl::sound_info` structure that must be filled by subclasses. Sound info contains the sample rate, the channel count and the frame count of the entire sound (or `std::numeric_limits<std::uint64_t>::max()` if the sound is infinite (i.e. is a generator)). The last info is if the stream is seekable, some format or generators may not be seekable (we can't move to a specific frame). 

Sound reader also defines `swl::sound_reader_options` that should not be ignored by subclasses, the Swell sound reader's subclasses use it as follow:
* `none`: default behavior consume the source directly and decode on reads (the source must stay alive during the entire usage)
* `buffered`: store the entire source in memory (make a copy, so the source may be dropped after construction), and decode it on reads
* `decoded`: decode the entire source and store it in memory. This will use more memory (since the swell native format is float32, which is one of the heaviest but most useful for audio processing) but it will reduce the processing time of reads.

You will almost never use the subclasses of sound reader directly, the file sound_file.hpp defines some free functions that will detect the format of the file and use the correct sound reader subclass to use. Simply use the `swl::open_file(path, options)` and let it construct you reader.  

```cpp
swl::sound_reader wave{swl::open_file("such.wave")};
swl::sound_reader ogg{swl::open_file("wow.ogg")};
swl::sound_reader flac{swl::open_file("amazing.flac")};
```

# Audio worlds

Defined in [<swell/audio_world.hpp>](https://github.com/Alairion/captal-engine/blob/master/swell/src/swell/audio_world.hpp)

`swl::audio_world` is the main class of audio mixing and spatialization, it works together with `swl::sound` and `swl::listener`.  
An audio world is a virtual world of sounds and listeners. A world can contains any number of sounds and listeners, each listener will generates its own version of the audio depending on its own parameters (mainly position and direction), even if the sounds in the scene are identical. Most times, especially in video games, you will use only one listener for your entire world. Sounds are bound to the audio world they where constructed with, but listener are only bound before each generation of audio samples and unbound right after it.  
The world has a specific sample rate specified at construction, sounds must share this sample rate to prevent from audio distortions. Listeners specify the number of output channels, for now only mono (1) and stereo (2) is supported.  
Spatialization is only supported for mono sounds. If you use a mono listener only attenuation (based on distance) will be applied.

```cpp
swl::audio_world world{44100}; //44100Hz audio world
swl::sound sound{world, swl::open_file(path)}; //A sound loaded from file
sound.start(); //Sounds are stopped by default
swl::listener listener{2}; //Stereo listener

world.bind_listener(listener); //Bind the listener
world.generate(44100); //generated one second of audio
//listener is now unbound

std::vector<float> data{};
data.resize(44100 * 2); //Store one second of stereo at 44100Hz
listener.drain(std::data(data), 44100); //Get the data from the listener audio queue
//data now contains the spatialized audio
```

# Audio pulser

Defined in [<swell/audio_pulser.hpp>](https://github.com/Alairion/captal-engine/blob/master/swell/src/swell/audio_pulser.hpp)

The previous part was actually not the way you will probably use the library. Most applications don't want offline but real time audio processing. To achieve this Swell contains some helper classes, but the main one is `swl::audio_pulser`.  

The audio pulser is an asynchronous class (i.e. it contains a thread) that will perform audio processing through an audio world in background. It can be temporarily stopped if needed. Sounds and listeners are internally synchronized so you don't need to worry about data races.

Since the audio world unbind all listeners everytime it generates audio, listener can be bound to an audio pulser instead though `pulser.bind(listener)` and will return a `swl::listener_bind` to manipulate it. The listener bind is a kind of smart pointer (you access the actual listener through `*` or `->`) that will unregister the listener on destruction or if you call the `bind.unregister()`.

```cpp
swl::audio_pulser pulser{world}; //Construct a pulser that will process the audio world.
swl::listener_bind listener{pulser.bind(swl::listener{2})}; //Bind a listener
listener->set_direction(swl::vec3f{0.0f, 1.0f, 0.0f}); //Access the listener
pulser.start();
listener.unregister(); //unregister it
```

# Combine it all

The missing piece is the `swl::listener_bridge` class, that is a function object that is a suitable output stream callback. You just need to feed it with you listener and then give it to a stream as callback, and it will automatically drain audio samples from the listener to give it to the stream.

A complete example now:

```cpp
    swl::application application{};
    const swl::physical_device& device{application.default_output_device()};

    swl::audio_world world{44100};
    swl::sound sound{world, swl::open_file(u8"super_sound.ogg")};
    swl::audio_pulser pulser{world};
    swl::listener_bind listener{pulser.bind(swl::listener{2})};

    const swl::stream_info info
    {
        .format        = swl::sample_format::float32,
        .channel_count = 2,
        .sample_rate   = 44100,
        .latency       = device.default_low_output_latency()
    };

    swl::stream stream{application, device, info, swl::listener_bridge{*listener}};

    //Start everything
    sound.start();
    pulser.start(); //You should start the pulser before the stream
    stream.start();

    std::this_thread::sleep_for(std::chrono::seconds{10});
```