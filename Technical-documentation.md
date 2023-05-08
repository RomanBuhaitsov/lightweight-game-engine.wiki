## Lightweight Game Engine: Technical Documentation

The Lightweight Game Engine is a comprehensive, cross-platform boilerplate code designed to streamline the development of 2D games in C++. It is compatible with Linux, Windows, and MacOS platforms. The engine incorporates a variety of essential features such as sound management, I/O management, sprites, game objects, physics, camera, texture management, rendering, and level management.

### Component Communication
Communication between components is facilitated by a messaging system that employs a Message Bus class. Any component that inherits from the BusNode class is connected to the message bus and can send and receive events. This structure enables the easy extension of components to emit or receive new types of events.

### Technologies
The engine primarily utilizes SDL2 and Box2D technologies. SDL2 is employed for gathering user input and rendering, while Box2D is responsible for managing the game world and physics.

### Configuration
Project configuration is managed through environment variables in the Config class. This allows for the manipulation of various settings such as windowed or fullscreen mode, window resolution, and frame rate.

### Dependency Management
The engine relies on the vcpkg package for dependency management. vcpkg is an open-source C++ library management tool that simplifies the process of acquiring, building, and managing C++ libraries across different platforms.

###Running the Project
Follow the steps below to install dependencies, build dependencies, build the project, and run the game engine:

- Installing Dependencies:   
```
cd src && vcpkg install && cd ..
```
- Building Dependencies:   
```
cmake -B build -S ./src -DCMAKE_TOOLCHAIN_FILE=$HOME/vcpkg/scripts/buildsystems/vcpkg.cmake
```
- Building the Project:  
```
cmake --build build
```
### Running the Engine:
From the project root directory, run:
```
./build/lightweight-game-engine
```

### Future Improvements
The initial implementation scope included game progress saving through serialized configurations saved to a file. However, this feature is not yet implemented and can be considered for future updates.