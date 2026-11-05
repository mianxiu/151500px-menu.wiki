# 开发与贡献

这里面向修改源码、构建发行包或排查实现问题的开发者。普通用户无需配置开发环境，直接按[安装指南](Installation)使用发行包。

## 项目由什么组成

| 目录／组件 | 职责 |
| --- | --- |
| `native/HotkeyHost.cpp` | Windows 快捷键识别和事件转发 |
| `native/MenuHost.cpp` | C++／Dear ImGui／DirectX 11 原生菜单及编辑面板 |
| `backend/` | Python 后台、目标校验、任务、配置、安装更新和本机服务 |
| `frontend/` | SolidJS 后台管理界面；不是 PS 菜单渲染器 |
| `uxp/offline-probe/` | 安装到 PS 内的本地执行插件 |
| `jsx/` | 仍在使用的脚本资源，包括受支持旧版 PS 的预览执行路径 |
| `tests/`、`tools/` | 自动回归、构建、诊断和隔离 PS 验证 |

主程序把原生组件、后台网页和插件资源打包在一起。PS 执行端使用本地文件通信，后台页面使用本机回环服务；不会把文档提交到项目云端。

## 准备环境

在 Windows 上准备 Python 3.11、Node.js／npm 和支持 C++17 的 MinGW-w64 `g++`，编译器加入 PATH。克隆源码后，在仓库根目录执行：

```powershell
python -m venv .venv
./.venv/Scripts/python.exe -m pip install -r requirements-build.txt
npm --prefix frontend ci
npm --prefix frontend run build
./start.ps1
```

构建统一 EXE：

```powershell
./build-exe.ps1
```

脚本构建原生热键、菜单和前端，再冻结主程序。具体依赖与命令以构建脚本为准，不使用历史独立安装器替代当前入口。

## 提交前验证

```powershell
./.venv/Scripts/python.exe -m unittest discover -s tests
npm --prefix frontend test
```

还需完成改动相关的真实 PS 检查；自动测试、构建成功、切换实际入口和实机验收是不同状态。不要重发未知任务，不因测试而强制中断 PS。

UI 改动遵循[文字与共享控件规则](UI-Typography)，文档改动遵循[文档写作规则](Documentation-guide)。功能行为变化后更新对应使用说明，测试流水进入技术资料。

[仓库协作规则](https://github.com/mianxiu/151500px-menu/blob/master/AGENTS.md) · [项目目录](https://github.com/mianxiu/151500px-menu/blob/master/docs/DIRECTORY.md) · [完整资料索引](Reference)
