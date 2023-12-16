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

# Hooking cocos2d lib
here is hook for `CCSprite::createWithSpriteFrameName_H(const char*)`<br>
its label is "?**createWithSpriteFrameName**@**CCSprite**@cocos2d@@SAPAV12@PBD@Z"<br>
u can found same labels in libcocos2d.dll to hook other functions<br>
```cpp
CCSprite* (__cdecl* CCSprite_createWithSpriteFrameName)(const char*);//"?createWithSpriteFrameName@CCSprite@cocos2d@@SAPAV12@PBD@Z"
CCSprite* CCSprite_createWithSpriteFrameName_H(const char* name) {

    ur code here...

    return CCSprite_createWithSpriteFrameName(name);
}

//call it in process attach call, etc
void CreateCocosHooks() {
    CC_HOOK("?createWithSpriteFrameName@CCSprite@cocos2d@@SAPAV12@PBD@Z", CCSprite_createWithSpriteFrameName);
}
```

# Hooking game
lets make hook code the `MenuLayer::init()`<br>
its adress is "0x1907b0"<br>
u can found it in [Geode Bindings](https://github.com/search?q=repo%3Ageode-sdk/geode%200x1907b0&type=code)
 or [mats_dump](https://github.com/search?q=repo%3Amatcool%2Fre-scripts%200x1907b0&type=code)<br>
```cpp
bool(__thiscall* MenuLayer_init)(MenuLayer*);//0x1907b0
bool __fastcall MenuLayer_init_H(MenuLayer* self) {
    MenuLayer_init(self);
    self->me = self;
    twoTimesBoolCallEscapeByParrentNode(self);//fucking works

    ur code here...

    return CCSprite_createWithSpriteFrameName(name);
}
```
and `MenuLayer::onCreator(CCObject*)`
```cpp
void(__thiscall* MenuLayer_onCreator)(MenuLayer*, CCObject*);//0x191cd0
void __fastcall MenuLayer_onCreator_H(MenuLayer* self, void*, CCObject* pSender) {
    MenuLayer_onCreator(self, pSender);
    ModUtils::log(__FUNCTION__); //prints MenuLayer_onCreator_H
}
```
add function that may be called in process attach call
```cpp
void CreateMenuLayerHooks() {
    HOOK(base + 0x1907b0, MenuLayer_init);
    HOOK(base + 0x191cd0, MenuLayer_onCreator);
}
```

# MappedHooks
MappedHooks created by Cvolton<br>
honestly idk if it has useful changes but
```cpp
//present u MappedHooks created by Cvolton
void __fastcall OptionsLayer_customSetup(OptionsLayer* self) {
    //as u see here is more interesting original getting
    MappedHooks::getOriginal(OptionsLayer_customSetup)(self);
    twoTimesVoidCallEscapeByParrentNode(self);//fucking works
    
    ur code here...
}

void CreateOptionsLayerHooks() {
    MappedHooks::registerHook(base + 0x1dd420, OptionsLayer_customSetup);
}