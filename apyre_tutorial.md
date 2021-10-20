# Apyre tutorial

Apyre is a simple, straightforward, windowing and input management library. If you have ever used SDL, SFML or bigger library like Qt or GTK, you will have no trouble dealing with it. Unlike other windowing library, **Apyre is designed to be used with Vulkan surfaces only, there are no software renderer nor support for other graphics API.**

# Initialization

Defined in [<apyre/application.hpp>](https://github.com/Alairion/captal-engine/blob/master/apyre/src/apyre/application.hpp)

Apyre have it's own "application" class: `apr::application`. This class' constructor take a single parameter, an `apr::application_extension` specifying the extensions you want (there is, at the moment only one extension, and it is Windows only). So initialization is literally one line:  

```cpp
apr::application application{};
```

# Windows

Defined in [<apyre/window.hpp>](https://github.com/Alairion/captal-engine/blob/master/apyre/src/apyre/window.hpp)

The class `apr::window` is the class to handle windows. `apr::window`'s constructor takes the application, a string for the title, the width and height in pixels and an optional combination of `apr::window_options` enum values. 

```cpp
apr::window window{application, "My window", 640, 480, apr::window_options::resizable};
```

The window has most functions you may think it has. You can move it, resize it, change settings... or get the current size, the current position...

# Inputs

There are two kinds of inputs, the global state of the input devices and the events that report all changes of state of the input devices.
You should always use the events whenever possible.

The global inputs functions are defined in [<apyre/inputs.hpp>](https://github.com/Alairion/captal-engine/blob/master/apyre/src/apyre/inputs.hpp)  
The events functions are defined in [<apyre/event.hpp>](https://github.com/Alairion/captal-engine/blob/master/apyre/src/apyre/event.hpp) 

To poll events you could use the event queue of the application directly, but Apyre defines an event iterator that is easier to use.  
`apr::event_iterator` is an input iterator, to poll (or wait) event for a specific window, do this:  
```cpp
//This will wait (i.e. block the thread) for event
for(auto&& event : apr::event_iterator{application, window, apr::event_mode::wait})
{
    //apr::event is a std::variant of various apr::xxx_event, so you may use it as you want (visitor pattern, holds_alternative, ...)
    if(std::holds_alternative<apr::window_event>(event))
    {
        if(std::get<apr::window_event>(event).type == apr::window_event::closed)
        {
            break;
        }
    }
}
```

If you construct an `apr::event_iterator` without giving a specific window, you will poll the global events. What events you will get from global event polling will depend of many parameters (OS, system config, ...).

# Monitors

You can enumerate the monitors with `application.enumerate_monitors()`, and query the main monitor with `application.main_monitors()`. `apr::monitor` contains informations about resolution, DPI, position on the virtual screen.