<br>
<h3 align="center">ModUtils</h3>
<p align="center" draggable="true">its cpp object that contains... Utilities for mods!!!</p>
<br>

# for getting it u need
- add ce source files for target library and curly-eureka itself in CMakeLists.txt
```cmake
#curly-eureka
include("C:\\Users\\Lenovo\\source\\curly-eureka\\CURLY-EUREKA-INCL.cmake") # "\" must be escaped by \\
add_library(${PROJECT_NAME} SHARED ${YOUR_MOD_SOURCES} ${curly_eureka_src})
```
- include header file
```cpp
#include "mod_utils.hpp"

BOOL APIENTRY DllMain(HMODULE hModule, DWORD ul_reason_for_call, LPVOID lpReserved) {
    if (ul_reason_for_call == DLL_PROCESS_ATTACH) {
        //now u can use one of that header definitions
        ModUtils::log("we love... we lie... unno");
    }
    return TRUE;
}
```

# description of header definitions
<h3 align="end"><code>cocos2d::CCSprite* ModUtils::createSprite(const char* name)</code></h3>

also as:
```cpp
//create sprite or placeholrer
cocos2d::CCSprite* createSprite(const char* name);
//create sprite only from medium scale factor
cocos2d::CCSprite* createSprite(const char* name, bool IgnoreScaleFactor);
//sd - 1.0, hd - 2.0, uhd - 4.0
cocos2d::CCSprite* createSprite(const char* name, float ScaleFactor);
```

Its creating sprite honestly.<br>
Will try create with sprite frame name (from sprite sheet), or just create (from file).<br>
If there is no sprite it will return placeholder with sprite name<br>


![image](https://github.com/user95401/curly-eureka/assets/90561697/d774df94-ceca-4528-8fe7-bddb5a4f0aaa)

ScaleFactor stuff may be used if u dont want create other scale variants of sprite

![image](https://github.com/user95401/curly-eureka/assets/90561697/64318777-78e4-44fc-ad69-c6bcca6d5782)

<h3 align="end"><code>cocos2d::CCSprite* ModUtils::createPlaceholder()</code></h3>

<p>
Its creating sprite with construction of square02b_001.png sub sprites.<br>
Looks like emo textures (pink and black cell)<br>
</p>

![plhldr showcase](https://github.com/user95401/curly-eureka/assets/90561697/2739353c-ab1b-4dec-9e34-3e3d7b556843)

<h3 align="end"><code>cocos2d::CCPoint ModUtils::getCenterPoint()</code></h3>

<p>
just cocos2d::CCPoint(cocos2d::CCMenu::create()->getPosition())<br>
because CCMenu creates instantly with screen center pos
</p>

<h3 align="end"><code>cocos2d::CCAction* ModUtils::CreateRGB(float speed, bool is_reverse)</code></h3>
also as:

```cpp
cocos2d::CCAction* ModUtils::CreateRGB(float speed)
```

<p>
creating rgb animation that u can apply to node
</p>

<h3 align="end"><code>gd::CCMenuItemSpriteExtra* ModUtils::createTextButton(cocos2d::CCLayer* parent, const char* text, cocos2d::SEL_MenuHandler handler, int width, float height, float scale)</code></h3>

creating menu item with ButtonSprite

example:
```cpp
CCMenuItemSpriteExtra* onMyProfileItem = ModUtils::createTextButton(
    self, //cocos2d::CCLayer* parent
    "openup parental control XD", //const char* text
    menu_selector(MenuLayer::onMyProfile), //cocos2d::SEL_MenuHandler handler
    CCLabelTTF::create("openup mine profile", "Arial", (32) - 0.6f)->getContentSize().width, //int width (silly auto calculation)
    0, //float height
    1.0f //float scale
);
onMyProfileItem->setPosition(ModUtils::getCenterPoint());
Menu->addChild(onMyProfileItem);
```
![image](https://github.com/user95401/curly-eureka/assets/90561697/dab35174-e2af-49dd-82d9-4d7ee513d234)

<h3 align="end"><code>bool ModUtils::write_bytes(const std::uintptr_t address, std::vector<uint8_t> const& bytes)</code></h3>

Write current process memory with bytes vector
```cpp
WriteProcessMemory(
    GetCurrentProcess(), //HANDLE hProcess
    reinterpret_cast<LPVOID>(address), //LPVOID lpBaseAddress
    bytes.data(), //LPCVOID lpBuffer
    bytes.size(), //SIZE_T nSize
    nullptr //SIZE_T* lpNumberOfBytesWritten
);
```

<h3 align="end"><code>std::string ModUtils::getRandomFileNameFromDir(std::string path, std::string or_else)</code></h3>

return string as relative path of random file in target directory
```cpp
ModUtils::log(ModUtils::getRandomFileNameFromDir("Resources", "no res!?"));
ModUtils::log(ModUtils::getRandomFileNameFromDir("Resources", "no res!?"));
ModUtils::log(ModUtils::getRandomFileNameFromDir("Resources", "no res!?"));
ModUtils::log(ModUtils::getRandomFileNameFromDir("Resources", "no res!?"));
ModUtils::log(ModUtils::getRandomFileNameFromDir("Resources", "no res!?"));
```
![image](https://github.com/user95401/curly-eureka/assets/90561697/64d4a030-17db-4002-ac5b-011fee299e63)

<h3 align="end"><code>bool ModUtils::ttcallesc(cocos2d::CCNode* pCCNode)</code></h3>

[FOR GEODE LOADER](https://github.com/user95401/curly-eureka/wiki/Geode-Loader#twotimescallescapebyparrentnode--modutilsttcallescccnode)
<br>return true if pCCNode already has child with MOD_SEED tag

<h3 align="end"><code>void ModUtils::setupModSeed()</code></h3>

[FOR GEODE LOADER](https://github.com/user95401/curly-eureka/wiki/Geode-Loader#twotimescallescapebyparrentnode--modutilsttcallescccnode)
<br>generates a random number and defines it in MOD_SEED

<h3 align="end"><code>int ModUtils::getModSeed()</code></h3>

[FOR GEODE LOADER](https://github.com/user95401/curly-eureka/wiki/Geode-Loader#twotimescallescapebyparrentnode--modutilsttcallescccnode)
```cpp
return MOD_SEED;
```

<h3 align="end"><code>std::filesystem::path ModUtils::GetModPath()</code></h3>

returns std::filesystem::path of self
```cpp
ModUtils::log(ModUtils::GetModPath().string());
```
![image](https://github.com/user95401/curly-eureka/assets/90561697/dd89345b-7460-4d58-a858-0701b57c9109)

<h3 align="end"><code>std::string ModUtils::GetModName()</code></h3>
get name of mod via parsing GetModPath()

<h3 align="end"><code>std::string ModUtils::GetModName()</code></h3>
get name of mod via parsing GetModPath()

<h3 align="end"><code>std::string ModUtils::GetModDev()</code></h3>
get developer of mod via parsing GetModPath()
<br>note: name of dll must be like developer.mod.dll

<h3 align="end"><code>void ModUtils::log(std::string msg, std::string prefix, bool milliseconds)</code></h3>

also as:
```cpp
void log(std::string msg, std::string prefix);
void log(std::string msg, bool milliseconds);
void log(std::string msg);
```
simple printf with time and mod name
<br>![image](https://github.com/user95401/curly-eureka/assets/90561697/ae2f60f0-9fd6-4611-8aeb-9937145a15cd)

<h3 align="end"><code>std::vector<std::string> ModUtils::explode(const std::string& str, const char& ch)</code></h3>

create strings vector by splitting string with separator char
```cpp
ModUtils::log(ModUtils::explode("zero_str.str1.strTwo", '.')[2]);
ModUtils::log(ModUtils::explode("zero_str.str1.strTwo", '.')[1]);
```

![image](https://github.com/user95401/curly-eureka/assets/90561697/50f38a86-c4c7-4f5e-9b9b-7ff9e41caf78)

<h3 align="end"><code>void ModUtils::strToLower(std::string& str)</code></h3>
set every char of string to lower

<h3 align="end"><code>void ModUtils::copyToClipboard(const char* text)</code></h3>
its copy text to clipboard...

<h3 align="end"><code>void ModUtils::copyToClipboard(const char* text, cocos2d::CCLayer* parent)</code></h3>
calls copyToClipboard(text) and popups on parent the text on black bg that says "Copied to clipboard"
<br>for me dont working btw

<h3 align="end"><code>std::string ModUtils::url_encode(const std::string& value)</code></h3>
for exaple: "(*&*$()   101 cvcds /*-`1мивфд" => "(*%26*%24()+101+cvcds+%2F*-%601мивфд"

<h3 align="end"><code>std::string ModUtils::base64_encode(const std::string& in)</code></h3>
for exaple: "dW5ubw==" => "unno"

<h3 align="end"><code>std::string ModUtils::base64_encode(const std::string& in)</code></h3>
for exaple: "unno" => "dW5ubw=="

<h3 align="end"><code>cocos2d::CCNode* ModUtils::TheNodeOrSomeNode(cocos2d::CCNode* node)</code></h3>
if node is bad it return new ccnode to escape crash