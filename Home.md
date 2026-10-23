# Photoshop Menu

Photoshop Menu 是一个 Windows 上的 Photoshop 辅助工具。它把常用的图层操作放到鼠标附近：按 **CapsLock** 打开菜单，完成选层、排序、标色、新建图层、调色或文字拆分，减少来回寻找菜单和面板的操作。

它由电脑上常驻的主程序和安装在 Photoshop 内的执行插件组成。普通用户下载发行包即可使用，无需安装 Python、Node.js 或 Adobe 开发工具。

**[下载最新版](https://github.com/mianxiu/15100px-menu/releases/latest) · [快速开始](Quick-start) · [安装指南](Installation) · [反馈问题](https://github.com/mianxiu/15100px-menu/issues)**

## 先了解三个入口

| 入口 | 可以做什么 |
| --- | --- |
| 在 PS 中按 CapsLock | 在鼠标附近打开菜单；根据画布、图层面板或首页提供对应操作 |
| 在 PS 中单独按 F | 搜索已打开文档中的图层，按类型筛选并定位 |
| 双击系统托盘图标 | 打开后台，设置快捷键、管理插件、更新和查看任务 |

CapsLock **短按后松开**会固定菜单，可以直接点击按钮。**长按并划向按钮后松开**会执行该操作；移回中心或空白处松开则取消。按 Esc 可以关闭。

## 能帮你完成什么

| 想做的事 | 对应功能 |
| --- | --- |
| 快速选层、标色、创建图层、复制样式 | [菜单与快捷键](Menu-guide) |
| 把图层移到组内或整个文档的顶部／底部 | [图层排序](Layer-sorting) |
| 每个选中层分别转智能对象，或合成一个对象 | [智能对象转换](Individual-smart-objects) |
| 从很多图层里找到目标 | [图层搜索](Layer-search) |
| 把一个文字层按行分成多个可编辑文字层 | [文本拆分](Text-tools) |
| 调整颜色、描边、渐变、蒙版羽化和密度 | [颜色与蒙版](Mask-preview) |

## 菜单长什么样

<img src="https://raw.githubusercontent.com/wiki/mianxiu/15100px-menu/images/caps-0.4.254.png" width="620" alt="文字图层菜单示例：左侧选择，上方排序，右侧移动和智能对象，下方颜色标签与创建图标">

这是 0.4.254 的原生渲染示例（保留作布局参考），不是 PS 实屏截图。按钮会随当前图层类型、选择数量和鼠标所在区域变化；不能执行的操作会隐藏或禁用。

## 从哪里开始阅读

- 第一次使用：读[快速开始](Quick-start)，再按[安装指南](Installation)配置。
- 已经安装：直接从上面的功能表找到要做的事。
- 菜单没出现、插件没连接或更新失败：查[故障排查](Troubleshooting)。
- 想了解支持范围、开发或测试：查[版本状态](Versions)和[资料索引](Reference)。

使用环境为 Windows 10／11 x64。Photoshop 的声明最低版本和实际验证范围见[安装与兼容性](Installation)。
