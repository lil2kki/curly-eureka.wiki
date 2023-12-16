<br>
<h3 align="center">HooksUtils</h3>
<p align="center" draggable="true">MinHook stuff...</p>
<br>

There's not much to write about it here



# for getting it u need
- add curly-eureka itself in CMakeLists.txt
```cmake
#curly-eureka
include("C:\\Users\\Lenovo\\source\\curly-eureka\\CURLY-EUREKA-INCL.cmake") # "\" must be escaped by \\
```
- include header file
```cpp
#include "HooksUtils.hpp"
```

```cpp
#include "HooksUtils.hpp"

all the code...

BOOL APIENTRY DllMain(HMODULE hModule, DWORD ul_reason_for_call, LPVOID lpReserved) {
    if (ul_reason_for_call == DLL_PROCESS_ATTACH) {
        //now u can use macro and functions of that header
        DISABLE_HOOKS_LOGGING();
    }
    return TRUE;
}
```