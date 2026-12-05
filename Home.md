# 151500px-menu

151500px-menu 是一个 Windows 上的 Photoshop 辅助工具。它把常用的图层操作放到鼠标附近：按 **CapsLock** 打开菜单，完成选层、排序、标色、新建图层、调色或处理文字，减少来回寻找菜单和面板的操作。

它由电脑上常驻的主程序和安装在 Photoshop 内的执行插件组成。普通用户下载发行包即可使用，无需安装 Python、Node.js 或 Adobe 开发工具。

**[下载最新版](https://github.com/mianxiu/151500px-menu/releases/latest) · [快速开始](Quick-start) · [安装指南](Installation) · [反馈问题](https://github.com/mianxiu/151500px-menu/issues)**

## 先了解常用入口

| 入口 | 可以做什么 |
| --- | --- |
| 在 PS 中按 CapsLock | 在鼠标附近打开菜单；根据画布、图层面板或首页提供对应操作 |
| 在 PS 中按 Ctrl+F | 搜索已打开文档中的图层，按类型筛选并定位 |
| 在 PS 中单独按 F | 聚焦所选内容；长按持续显示边框，松开恢复视图 |
| 双击系统托盘图标 | 打开后台，设置快捷键、管理插件、更新和查看任务 |

CapsLock **短按后松开**会固定菜单，可以直接点击按钮。**长按并划向按钮后松开**会执行该操作；移回中心或空白处松开则取消。按 Esc 可以关闭。

## 能帮你完成什么

| 想做的事 | 对应功能 |
| --- | --- |
| 快速选层、标色、创建图层、复制样式 | [菜单与快捷键](Menu-guide) |
| 把图层移到组内或整个文档的顶部／底部 | [图层排序](Layer-sorting) |
| 每个选中层分别转智能对象，或合成一个对象 | [智能对象转换](Individual-smart-objects) |
| 从很多图层里找到目标 | [图层搜索](Layer-search) |
| 编辑、查找替换、整理、拆分文字或制作独立表格 | [文本工具](Text-tools) |
| 调整颜色、描边、渐变、蒙版羽化和密度 | [颜色与蒙版](Mask-preview) |
| 在画布上旋转渐变、取色、多选节点，或在独立窗口编辑 | [渐变编辑](Gradient-editor) |

## 菜单长什么样

<img src="https://raw.githubusercontent.com/wiki/mianxiu/151500px-menu/images/caps-0.4.322.png" width="620" alt="Caps菜单示例：上下智能对象按钮与紧凑快捷键栏">

这是0.4.322的历史原生渲染示例，用于说明环绕菜单形态，不是PS实屏截图。当前智能对象已移至颜色标签左侧，底部快捷键留白进一步收紧。按钮会随当前图层类型、选择数量和鼠标所在区域变化；不能执行的操作会隐藏或禁用。

## 从哪里开始阅读

- 第一次使用：读[快速开始](Quick-start)，再按[安装指南](Installation)配置。
- 已经安装：直接从上面的功能表找到要做的事。
- 菜单没出现、插件没连接或更新失败：查[故障排查](Troubleshooting)。
- 想了解支持范围、开发或测试：查[版本状态](Versions)和[资料索引](Reference)。

使用环境为 Windows 10／11 x64。Photoshop 的声明最低版本和实际验证范围见[安装与兼容性](Installation)。
