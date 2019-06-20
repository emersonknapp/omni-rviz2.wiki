## Notes on Emscripten Colcon builds

* Use `vcs import src < rviz.repos` for setting up source workspace
* Use `docker pull candleends/ros2dev:emcc` for build environment
  * `docker run -it -v $(pwd):/root/ros/ candleends/ros2dev:emcc`

* The Emscripten toolchain file has issue - can't find the ament packages since it changes the following setting to only find packages in the crosscompile sysroots. TODO there's probably a good way around this
```
190c190
< set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
---
> # set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
```

* Invoking
  * Ignoring `osrf_testing_tools_cpp` because it's only needed to compile tests, but I can't yet figure out a way to have colcon ignore test_depends
```
colcon build --cmake-args \
  -DBUILD_TESTING=OFF \
  -DCMAKE_TOOLCHAIN_FILE=/root/emsdk/fastcomp/emscripten/cmake/Modules/Platform/Emscripten.cmake \
--packages-up-to rcutils --packages-ignore osrf_testing_tools_cpp
```


