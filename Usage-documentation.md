# Usage documentation

### Prerequisites
- vcpkg
- cmake
- c++ compiler std 17

### Running the Project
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



