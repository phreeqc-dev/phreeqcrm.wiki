### Windows

Command prompt

```cmd
cd \
git clone git@github.com:microsoft/vcpkg.git
cd vcpkg
setx VCPKG_ROOT "%CD%"
setx VCPKG_DEFAULT_TRIPLET x64-windows
exit
```

Powershell

```pwsh
cd \
git clone git@github.com:microsoft/vcpkg.git
cd vcpkg
setx VCPKG_ROOT "$PWD"
setx VCPKG_DEFAULT_TRIPLET x64-windows
exit
```

### Install yaml-cpp

```cmd
"%VCPKG_ROOT%\vcpkg" install yaml-cpp:x64-windows
```

```pwsh
&"$env:VCPKG_ROOT\vcpkg" install yaml-cpp:x64-windows
```


