1. download code and unarchive it to gd mods source codes folder (and rename it to curly-eureka)
> ![image](https://user-images.githubusercontent.com/90561697/227033356-e18d6fe6-284b-4d94-b971-ca573f4da4a7.png)
2. install [CMake](https://cmake.org)
3. install **Visual Studio 2019** with C++ CMake Tools for Windows
> ![image](https://user-images.githubusercontent.com/90561697/227034131-c2d156e7-64f9-4c66-8bf0-4525225429aa.png)
4. create CMake project (vs template)
5. to CMakeLists.txt
```
cmake_minimum_required(VERSION 3.10.0)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
cmake_policy(SET CMP0057 NEW)

project ("someMod") # change it

file(GLOB_RECURSE SOURCE_FILES src/*.cpp ../curly-eureka/*.cpp)
add_library(${PROJECT_NAME} SHARED ${SOURCE_FILES})
target_include_directories(${PROJECT_NAME} PRIVATE
  ../curly-eureka/minhook/include
  ../curly-eureka/gd.h/include
  ../curly-eureka/gd.h
  ../curly-eureka
)
add_subdirectory(../curly-eureka/cocos-headers cocos-headers-build)
add_subdirectory(../curly-eureka/minhook minhook-build)
target_link_libraries(${PROJECT_NAME} minhook cocos2d)
```
![image](https://user-images.githubusercontent.com/90561697/227295132-6333f31a-30fd-44fc-b42a-93d9726ea88b.png)

