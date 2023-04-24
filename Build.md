I did not envisage a build using Visual Studio, I recommend doing it through the console.

for convenience, open this [CTRL + ~]
![image](https://user-images.githubusercontent.com/90561697/234086060-fca1b659-e5b3-460d-a66c-b9feee192a66.png)

![image](https://user-images.githubusercontent.com/90561697/234086316-7b9cc0c2-26f7-40fe-a802-328595029d03.png)


before you start, you need to configure
```bash
cmake -B out -A win32
```
# Build
```bash
cmake --build out --config Release
```