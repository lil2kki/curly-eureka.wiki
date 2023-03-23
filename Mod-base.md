just create cpp file or use generated.
1. include
```cpp
#define WIN32_LEAN_AND_MEAN
#include <Windows.h>
#include <random>
#include <cocos2d.h>
#include <gd.h>
#include "../curly-eureka/mod_utils.hpp"
#include "../curly-eureka/mapped-hooks.hpp"
#include <MinHook.h>
```
> mod_utils have some utils like placeholder or copy to clipboard

> who wants ^v
> ```cpp
> using namespace cocos2d;
> using namespace gd;
> using namespace cocos2d::extension;
> ```
2. write_bytes func
```cpp
bool write_bytes(const std::uintptr_t address, std::vector<uint8_t> const& bytes){
    return WriteProcessMemory(GetCurrentProcess(), reinterpret_cast<LPVOID>(address), bytes.data(), bytes.size(), nullptr);
}
```
> of use example: 
> ```cpp
> //Trail Bug Fix (Fixes trail cutting on high refresh rates)
> write_bytes((DWORD)GetModuleHandleA("libcocos2d.dll") + 0xAE9BD, { 0xBB , 0xFF , 0x00 , 0x00 , 0x00 , 0x90 });
> //Verify Hack
> write_bytes(gd::base + 0x71D48, { 0xEB });
> ```
3. theard on dll load
```cpp
BOOL APIENTRY DllMain(HMODULE hModule, DWORD ul_reason_for_call, LPVOID lpReserved) {
    if (ul_reason_for_call == DLL_PROCESS_ATTACH)
        CreateThread(0, 0, thread_func, hModule, 0, 0);
    return TRUE;
}
```
4. main
```cpp
DWORD WINAPI thread_func(void* hModule) {
    // initialize minhook
    MH_Initialize();

    std::random_device os_seed;
    const unsigned int seed = os_seed();
    std::mt19937 generator(seed);
    std::uniform_int_distribution<int> distribute(250, 1000);
    int sleepMs = distribute(generator);
    Sleep(sleepMs);

    auto base = reinterpret_cast<uintptr_t>(GetModuleHandle(0));
    auto libcocos2d = (DWORD)GetModuleHandleA("libcocos2d.dll");

    //something like MHook::registerHook(base + 0x1907b0, MenuLayer_init); here

    // enable all hooks you've created with minhook
    MH_EnableHook(MH_ALL_HOOKS);

    return 0;
}
```
### hook may looks like
```cpp
bool __fastcall MenuLayer_init(MenuLayer* self) {
    if (!MHook::getOriginal(MenuLayer_init)(self)) return false;
    //some shit or genius things here
    return true;
}
```
or
```cpp
void __fastcall MenuLayer_onCreator(MenuLayer* self, void* a, cocos2d::CCObject* pSender) {
    auto scene = CCScene::create();
    scene->addChild(GJGarageLayer::create());
    CCDirector::sharedDirector()->pushScene(CCTransitionFade::create(0.5f, scene));
}
```
#### common view
```cpp
#define WIN32_LEAN_AND_MEAN
#include <Windows.h>
#include <random>
#include <cocos2d.h>
#include <gd.h>
#include "mod_utils.hpp"
#include "mapped-hooks.hpp"
#include <MinHook.h>
using namespace cocos2d;
using namespace gd;
using namespace cocos2d::extension;

bool write_bytes(const std::uintptr_t address, std::vector<uint8_t> const& bytes) {
    return WriteProcessMemory(GetCurrentProcess(), reinterpret_cast<LPVOID>(address), bytes.data(), bytes.size(), nullptr);
}

bool __fastcall MenuLayer_init(MenuLayer* self) {
    if (!MHook::getOriginal(MenuLayer_init)(self)) return false;
    //some shit or genius things here
    CCSprite* spr = ModUtils::createSpriteOrPlaceholder("tutorial_01.png");
    spr->setPosition(CCMenu::create()->getPosition()); //idk why but CCMenu creates with center position 😏
    self->addChild(spr,10,666);
    return true;
}
DWORD WINAPI thread_func(void* hModule) {
    // initialize minhook
    MH_Initialize();

    std::random_device os_seed;
    const unsigned int seed = os_seed();
    std::mt19937 generator(seed);
    std::uniform_int_distribution<int> distribute(250, 1000);
    int sleepMs = distribute(generator);
    Sleep(sleepMs);

    auto base = reinterpret_cast<uintptr_t>(GetModuleHandle(0));
    auto libcocos2d = (DWORD)GetModuleHandleA("libcocos2d.dll");

    MHook::registerHook(base + 0x1907b0, MenuLayer_init);

    // enable all hooks you've created with minhook
    MH_EnableHook(MH_ALL_HOOKS);

    return 0;
}
BOOL APIENTRY DllMain(HMODULE hModule, DWORD ul_reason_for_call, LPVOID lpReserved) {
    if (ul_reason_for_call == DLL_PROCESS_ATTACH)
        CreateThread(0, 0, thread_func, hModule, 0, 0);
    return TRUE;
}
```