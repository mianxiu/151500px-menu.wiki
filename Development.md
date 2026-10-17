# 从源码运行、构建与验证

文档整理基于 v0.4.155／UXP 0.3.23，不修改已发布的二进制。

## 环境与启动

Windows 10／11 x64、Python 3.11、Node.js 18+、MinGW-w64 `g++`（C++17）；实际图层操作还需 Photoshop ≥24.0.1 与已加载的内置 UXP。管理窗口优先使用 Edge。

在项目根目录运行：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
npm --prefix frontend install
npm --prefix frontend run build
.\start.ps1
```

`start.ps1` 优先 `.venv`，兼容原工作区 `Scripts` 环境；默认驻留托盘。双击托盘打开后台，或访问 `http://127.0.0.1:15151`。可传 `-Headless` 或 `-Port 15152`。仅后台模式为 `python main.py --headless --no-desktop`，不提供图层操作。

前端开发可在后端运行后执行 `npm --prefix frontend run dev`；Vite 的 3001 端口代理到 15151，更改后端端口时同步修改代理。生产模式由后端提供 `frontend/dist`。

## 构建与验证

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-build.txt
.\build-exe.ps1
.\.venv\Scripts\python.exe tools/smoke-exe.py dist/PhotoshopMenu.exe
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
npm --prefix frontend test
```

已有前端产物可用 `-SkipFrontend`；运行入口被占用时用 `-OutputDirectory .runtime/release-candidate` 暂存。构建会生成原生菜单／热键并打入单文件 EXE；临时构建成功不代表用户已切换运行版本。

更新运行入口前，确认没有任务或待核对结果，正常退出旧服务，保留旧 EXE 和用户配置，再替换启动，并核对 EXE、HTTP 及原生组件。UXP 更新需另核对安装和 PS 加载版本，不能用暂存包代替真实运行验收。

单元、原生自测、浏览器与烟雾测试按各自范围记录。真实 PS 测试只用自建临时文档，核验目标、写后结果、一次撤销和恢复；实体 Caps／鼠标及跨配置验收另列，见[测试说明](Quiet-testing)与 [TODO](https://github.com/mianxiu/15100px-menu/blob/master/TODO.md)。

## 结构与资料

| 路径 | 用途 |
| --- | --- |
| `main.py`、`start.ps1`、`build-exe.ps1` | 启动与构建 |
| `backend/` | HTTP／WebSocket、桌面交互、设置、UXP 任务与安装管理 |
| `native/` | C++ Dear ImGui／Win32／DirectX 11 菜单与原生热键 |
| `frontend/` | SolidJS + Vite 后台管理 |
| `uxp/offline-probe/` | 内置生产 UXP 执行端 |
| `tools/`、`tests/` | 维护、构建及验证工具 |
| `docs/` | UI 规范、识别／更新／性能技术资料与首页图片 |
| `.runtime/`、`.local/` | 本地数据、诊断、原稿及回退资料，不提交 |
| `legacy/`、`jsx/` | 历史实验／兼容资源；不作为当前 UXP 写入回退 |

正式版数据以后台实际目录为准；开发日志位于 `.runtime/service.log` 与 `.runtime/overlay.log`。不要公开用户设置或凭据、删除待核对记录、分发私有设计原稿或用户 PSD。公共构建使用已生成的图标几何，无需完整 Figma 原稿。

[UI 指南](https://github.com/mianxiu/15100px-menu/blob/master/docs/UI-GUIDE.md) · [目录规范](https://github.com/mianxiu/15100px-menu/blob/master/docs/DIRECTORY.md) · [性能与测量范围](https://github.com/mianxiu/15100px-menu/blob/master/PERFORMANCE.md) · [历史 JSX 兼容格式与旧架构记录](Readme-archive-2026-10-17)
