1. dovnload code and unachive it to gd mods sources folder
> ![image](https://user-images.githubusercontent.com/90561697/227033356-e18d6fe6-284b-4d94-b971-ca573f4da4a7.png)
2. install [CMake](https://cmake.org)
3. install **Visual Studio 2019** with C++ CMake Tools for Windows
> ![image](https://user-images.githubusercontent.com/90561697/227034131-c2d156e7-64f9-4c66-8bf0-4525225429aa.png)
4. create CMake project
5. to CMakeLists.txt
```
file(GLOB_RECURSE SOURCE_FILES *.cpp ../curly-eureka/*.cpp)
add_library(${PROJECT_NAME} SHARED ${SOURCE_FILES})

if (${CMAKE_CXX_COMPILER_ID} STREQUAL Clang)
  # ensure 32 bit on clang
  set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -target i386-pc-windows-msvc")
  set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -target i386-pc-windows-msvc")
  add_definitions("--target=i386-pc-windows-msvc")
endif()

target_include_directories(${PROJECT_NAME} PRIVATE
  ../curly-eureka/minhook/include
  ../curly-eureka/gd.h/include
  ../curly-eureka/gd.h/
  ../curly-eureka/fmod
)

add_subdirectory(../curly-eureka/minhook)
add_subdirectory(../curly-eureka/cocos-headers build)
 
target_link_libraries(${PROJECT_NAME} minhook cocos2d)
target_link_libraries(${PROJECT_NAME} ../curly-eureka/fmod/fmod.lib)
target_link_libraries(${PROJECT_NAME} opengl32 ${CMAKE_SOURCE_DIR}/libraries/glew32.lib)
```
