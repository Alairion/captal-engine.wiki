# Build with CMake

Captal is currently build with **CMake 3.15.7+**, you **must have Git installed** on your system, because the CMake file will download and compile all dependencies.
Here is the list of available options for the CMakeFiles:

|  Option                          | Default |  Description 
| :------------------------------: | :-----: | :---:
| CAPTAL_USE_LTO                   | OFF     | Build Captal and its submodules with LTO enabled, if supported
| CAPTAL_USE_CUSTOM_C_FLAGS        | ON      | Build C submodules with predefined compiler options, if supported
| CAPTAL_BUILD_FOUNDATION_EXAMPLES | OFF     | Build Captal Foundation's examples if ON
| CAPTAL_BUILD_FOUNDATION_TESTS    | OFF     | Build Captal Foundation's unit tests if ON
| CAPTAL_BUILD_APYRE               | OFF     | Build Apyre if ON
| CAPTAL_BUILD_APYRE_STATIC        | OFF     | Build Apyre as a static library if ON
| CAPTAL_BUILD_APYRE_EXAMPLES      | OFF     | Build Apyre's examples if ON, does nothing if CAPTAL_BUILD_APYRE is off
| CAPTAL_BUILD_APYRE_TESTS         | OFF     | Build Apyre's unit tests if ON, does nothing if CAPTAL_BUILD_APYRE is off
| CAPTAL_BUILD_TEPHRA              | OFF     | Build Tephra if ON
| CAPTAL_BUILD_TEPHRA_STATIC       | OFF     | Build Tephra as a static library if ON
| CAPTAL_BUILD_TEPHRA_EXAMPLES     | OFF     | Build Tephra's examples if ON, implies CAPTAL_BUILD_APYRE. Does nothing if CAPTAL_BUILD_TEPHRA is off
| CAPTAL_BUILD_TEPHRA_TESTS        | OFF     | Build Tephra's unit tests if ON, implies CAPTAL_BUILD_APYRE. Does nothing if CAPTAL_BUILD_TEPHRA is off
| CAPTAL_BUILD_SWELL               | OFF     | Build Swell if ON
| CAPTAL_BUILD_SWELL_STATIC        | OFF     | Build Swell as a static library if ON
| CAPTAL_BUILD_SWELL_EXAMPLES      | OFF     | Build Swell's examples if ON. Does nothing if CAPTAL_BUILD_SWELL is off
| CAPTAL_BUILD_SWELL_TESTS         | OFF     | Build Swell's unit tests if ON. Does nothing if CAPTAL_BUILD_SWELL is off
| CAPTAL_BUILD_CAPTAL              | OFF     | Build Captal if ON, implies CAPTAL_BUILD_TEPHRA, CAPTAL_BUILD_APYRE and CAPTAL_BUILD_SWELL if ON
| CAPTAL_BUILD_CAPTAL_STATIC       | OFF     | Build Captal as a static library if ON
| CAPTAL_BUILD_CAPTAL_EXAMPLES     | OFF     | Build Captal's examples if ON. Does nothing if CAPTAL_BUILD_CAPTAL is off
| CAPTAL_BUILD_CAPTAL_TESTS        | OFF     | Build Captal's unit tests if ON. Does nothing if CAPTAL_BUILD_CAPTAL is off

For most usages, you will just want to enable CAPTAL_BUILD_CAPTAL (which will compile also all other modules), and CAPTAL_USE_LTO for release build.  
CAPTAL_BUILD_XXX_STATIC creates of a static library for the specified modules. Because both Captal and your application will link to Apyre, Swell and Tephra, I recommend to use one of the following combination of parameters to prevent code duplication:

* All dynamic (none) 
* Only Captal as a static library (CAPTAL_BUILD_CAPTAL_STATIC)
* All static (CAPTAL_BUILD_APYRE_STATIC + CAPTAL_BUILD_TEPHRA_STATIC + CAPTAL_BUILD_SWELL_STATIC + CAPTAL_BUILD_CAPTAL_STATIC)

## Windows

You must have CMake 3.15.7+, Git and either MSVC v142 (VS 16.11) or GCC MinGW 10.3+ installed and in $PATH$.

### With MSVC

```
$ cmake -DTEPHRA_USE_PLATFORM_WIN32=ON -DCAPTAL_BUILD_CAPTAL=ON -DCMAKE_BUILD_TYPE=Release -B ./build
$ cmake --build ./build --config Debug --parallel --target all install
$ cmake --build ./build --config Release --parallel --target all install
```

### With GCC MinGW

Debug:
```
$ cmake -DTEPHRA_USE_PLATFORM_WIN32=ON -DCAPTAL_BUILD_CAPTAL=ON -DCMAKE_BUILD_TYPE=Debug -B ./build
$ cmake --build ./build --parallel --target all install
```

Release:
```
$ cmake -DTEPHRA_USE_PLATFORM_WIN32=ON -DCAPTAL_BUILD_CAPTAL=ON -DCMAKE_BUILD_TYPE=Release -B ./build
$ cmake --build ./build --parallel --target all install
```
