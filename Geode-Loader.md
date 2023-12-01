<br>
<br>
<br>
<h1 align="center">Geode Loader (Geode SDK)</h1>
<p align="center">helluva hello, here is info about things that related to Geode</p>
<br>
<br>
<br>

## twoTimesCallEscapeByParrentNode | ModUtils::ttcallesc(CCNode*)
if u want create mod that will work on geode - this thing will be useful.<br>
Tulip hook (using by Geode Loader) has differences as a result of which the hook function with minhook is called 2 times.<br>
U can use this simple solution for escape this incident.

* [twoTimes**Bool**CallEscapeByParrentNode(pCCNode)](https://github.com/search?q=repo%3Auser95401/curly-eureka%20twoTimesBoolCallEscapeByParrentNode&type=code)
  > stop the code via return true; if layer init hook called 2 times
useful for traditional mod on Geode
* [twoTimes**Void**CallEscapeByParrentNode(pCCNode)](https://github.com/search?q=repo%3Auser95401/curly-eureka%20twoTimesVoidCallEscapeByParrentNode&type=code)
  > stop the code via return; if layer init hook called 2 times
useful for traditional mod on Geode
* [ModUtils::ttcallesc(cocos2d::CCNode* pCCNode)](https://github.com/search?q=repo%3Auser95401/curly-eureka%20ttcallesc&type=code)
  > return true if pCCNode already have node with tag [MOD_SEED](https://github.com/search?q=repo%3Auser95401/curly-eureka%20MOD_SEED&type=code)<br>
  > else add child node with tag [MOD_SEED](https://github.com/search?q=repo%3Auser95401/curly-eureka%20MOD_SEED&type=code)

## xd
* [geodeInstalled](https://github.com/search?q=repo%3Auser95401/curly-eureka%20geodeInstalled&type=code)
  > cocos2d::CCFileUtils::sharedFileUtils()->isFileExist("Geode.dll")