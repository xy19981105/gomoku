C++ 五子棋 App

这是一个用 C++17 编写的五子棋项目，包含两个版本：

- Windows 桌面 App：`src/win32_app.cpp`
- 控制台版本：`src/main.cpp`

桌面 App 支持点击棋盘落子、双人对战、人机对战、悔棋、新游戏、规则弹窗和胜负判断。仓库中的 `gomoku_app.exe` 是静态版 Windows 可执行文件，通常可以在其他 Windows 电脑上直接运行。

## 五子棋规则

1. 棋盘为 15 x 15。
2. 黑棋先手，双方轮流在棋盘空位落子。
3. 任意一方在横向、纵向或斜向连成五枚或更多同色棋子，即获胜。
4. 棋盘下满后仍无人获胜，则为平局。
5. 本程序采用自由五子棋规则，不启用禁手、三三、四四、长连禁手等职业规则限制。

## 直接运行

在 Windows 上双击运行：

```text
gomoku_app.exe
```

或者在 PowerShell 中运行：

```powershell
.\gomoku_app.exe
```

## 重新生成桌面 App

### 使用 MinGW / MSYS2

确认这个文件存在：

```powershell
C:\msys64\ucrt64\bin\g++.exe
```

然后运行：

```powershell
.\build_app_mingw.bat
.\gomoku_app.exe
```

如果手动编译，请先临时加入 MSYS2 路径：

```powershell
$env:Path = "C:\msys64\ucrt64\bin;$env:Path"
C:\msys64\ucrt64\bin\g++.exe -std=c++17 src\win32_app.cpp -municode -mwindows -static -static-libgcc -static-libstdc++ -lgdi32 -luser32 -o gomoku_app.exe
.\gomoku_app.exe
```

### 使用 Visual Studio C++

请安装 Visual Studio 的 “Desktop development with C++” 工作负载，然后从 “Developer PowerShell for VS 2022” 打开项目目录，运行：

```powershell
.\build_app_msvc.bat
.\gomoku_app.exe
```

### 使用 CMake

```powershell
cmake -S . -B build
cmake --build build --target gomoku_app
```

生成后运行：

```powershell
.\build\Debug\gomoku_app.exe
```

如果你的生成器使用 Release 目录，则运行：

```powershell
.\build\Release\gomoku_app.exe
```

## 生成控制台版

```powershell
cmake -S . -B build
cmake --build build --target gomoku
.\build\Debug\gomoku.exe
```

## VS Code includePath 报错

如果 VS Code 提示 `#include errors detected. Please update your includePath`，通常表示还没有安装 C++ 编译器，或 VS Code 没找到编译器。

- MinGW/MSYS2：安装后确认 `C:\msys64\ucrt64\bin\g++.exe` 存在，然后在 VS Code 右下角 C++ 配置中选择 `Windows MinGW`。
- Visual Studio C++：安装 “Desktop development with C++” 工作负载，然后在 VS Code 右下角 C++ 配置中选择 `Windows MSVC`。如果 `cl.exe` 仍找不到，请从 “Developer PowerShell for VS 2022” 打开 VS Code。
