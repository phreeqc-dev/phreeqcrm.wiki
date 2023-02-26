### Windows

Command prompt

```cmd
cd \
git clone git@github.com:microsoft/vcpkg.git
cd vcpkg
setx VCPKG_INSTALLATION_ROOT "%CD%"
setx VCPKG_DEFAULT_TRIPLET x64-windows
exit
```

Powershell

```pwsh
cd \
git clone git@github.com:microsoft/vcpkg.git
cd vcpkg
setx VCPKG_INSTALLATION_ROOT "$PWD"
setx VCPKG_DEFAULT_TRIPLET x64-windows
exit
```

### Install yaml-cpp

```cmd
"%VCPKG_INSTALLATION_ROOT%\vcpkg" install yaml-cpp:x64-windows
```

```pwsh
&"$env:VCPKG_INSTALLATION_ROOT\vcpkg" install yaml-cpp:x64-windows
```


