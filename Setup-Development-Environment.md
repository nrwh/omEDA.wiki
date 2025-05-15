# Windows 11
## 1. Install C Compiler
1. Download & install MSYS2: https://www.msys2.org/
2. Update the package database and core packages: `pacman -Syu`
3. Install the MinGW-w64 toolchain: `pacman -S mingw-w64-x86_64-toolchain`
4. Install make: `pacman -S make`
5. Add MinGW-w64 to PATH Environment Variable: `C:\msys64\mingw64\bin`
6. Add make to Path Environment Variable: `C:\msys64\usr\bin`
7. Verify Installation: `gcc --version`, `gdb --version`, `make --version`

## 2. Visual Studio Code Setup
1. Download & install VS Code: https://code.visualstudio.com/download
2. Install Extensions:
    - C/C++ by Microsoft
    - C/C++ Themes by Microsoft
    - Code Runner by Jun Han

## 3. raylib
1. Download and install raylib: [raylib-5.5_win64_mingw-w64.zip](https://github.com/raysan5/raylib/releases/download/5.5/raylib-5.5_win64_mingw-w64.zip)
2. Extract into C:/dev_libs/


