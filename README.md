# Navigation System

一个使用 C++17、Qt 6 Widgets 和 CMake 开发的桌面导航与交通模拟程序。

## 功能

- 随机生成道路网络，并保证地图连通
- 使用 KD-tree 查询坐标附近的道路节点
- 使用 Dijkstra 算法查找最短路径和结合路况的最快路径
- 模拟车辆流量与道路拥堵
- 在 Qt 图形界面中显示地图、路径、车辆并控制缩放

## 环境要求

- 支持 C++17 的编译器
- CMake 3.10 或更高版本
- Qt 6 Widgets
- Ninja（Windows 自动构建使用；本地构建可选）

如果 CMake 无法自动找到 Qt，请通过 `CMAKE_PREFIX_PATH` 指向 Qt 的安装目录。

## 构建

### macOS / Linux

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

Linux 可执行文件位于 `build/bin/navigation_system`。macOS 应用位于
`build/bin/navigation_system.app`。

### Windows（PowerShell）

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
.\build\bin\navigation_system.exe
```

推送到 `main` 或向 `main` 提交 Pull Request 时，GitHub Actions 会构建 Windows
版本并上传可下载的构建产物。

## 项目结构

```text
src/
├── algorithms/  # KD-tree、地图生成、路径查找和交通模拟
├── app/         # 应用入口与导航系统协调逻辑
├── core/        # 地图、节点和道路模型
└── ui/          # Qt 主窗口、地图组件与渲染逻辑
```

## 许可证

本仓库目前未声明开源许可证。除非仓库所有者另行授权，否则保留所有权利。
