# Photoshop Menu 使用说明

[167／UXP34已发布](https://github.com/mianxiu/15100px-menu/releases/tag/v0.4.167)，本机入口已更新：直接Caps选层／Shift追加／样式复制粘贴合并一次请求，保留目标捕获和写前校验；慢管理页面不阻塞操作。5层同会话事务中位低CPU182→159ms、正常177→143ms。137项真实PS事务通过（低CPU111、正常26）；本轮连按接受率没有提升，仍忙碌时拒绝，不排队或补按。完整范围及实体键鼠、故障办公机待验收项见[组合键执行](Caps-execution)。

v0.4.165／UXP0.3.32启用旧版独立预览；165发布时本机入口与该版本一致。PS24.0.1完整通道15项真实事务通过（双逻辑处理器13项、正常资源2项），覆盖确认一次撤销、取消恢复、失联、1000px、蒙版单独修改、像素蒙版、已有描边、渐变、20秒连续更新与35秒保持。实体Caps／鼠标下的画布显示仍未验收：自动界面工具仍在MXC启动时失败；不据API回执宣称屏幕效果已通过；本轮按用户要求发布，保留此验收限制。现代宿主及故障办公电脑仍待对应实机验证。详见[旧版独立预览](Legacy-preview)与[版本自检](Version-health)。

Photoshop Menu 是 Windows Photoshop 的鼠标附近快捷菜单，提供图层操作、形状编辑和独立后台管理。

## 从这里开始

| 想做什么 | 对应说明 |
| --- | --- |
| 下载并首次安装 | [安装与插件管理](Installation) · [最新正式下载](https://github.com/mianxiu/15100px-menu/releases/latest) |
| 了解菜单、默认快捷键和颜色编辑 | [操作菜单](Menu-guide) |
| 修改快捷键 | [后台下拉选择快捷键](Shortcut-settings) |
| 更新主程序或离线更新 | [应用更新](Updates) |
| 排查插件不加载、菜单或更新异常 | [故障排查](Troubleshooting) |
| 从源码运行、构建或验证 | [开发与构建](Development) |

## 功能与验证

- [任务状态与完成后恢复菜单](Menu-recovery)：旋转表示运行，蓝勾表示成功；图层菜单在成功后经新鲜快照恢复。
- [图层读取与执行优化](Layer-performance)：中部定位与新鲜目标校验。
- [创建树分流](Creation-trees)：大文档有界批量读取，小文档保留 DOM。
- [多类型图层测试](Layer-tests)：样式、智能对象、蒙版和大画布的验证范围。
- [旧版独立预览](Legacy-preview)：完整事务测试与屏幕验收范围。
- [版本变化自动自检](Version-health)：版本／能力变化后只读留证、后台提示与报告导出。
- [副屏低干扰测试](Quiet-testing)：低配优先、短批次和资源恢复；不等同真实集显或低内存电脑。

159交付时核验的主程序为 v0.4.159，内置／安装／PS 加载插件为 UXP 0.3.26；当前版本状态见本页开头。本机 PS 24.0.1 的事务验证与原生／浏览器测试不代替实体 Caps／鼠标及其他电脑验收。故障 i5／PS24.2 连续使用和另一台 Win10／PS2024 加载仍待对应电脑复测。

158／UXP25起[填充／描边与蒙版实时预览](Mask-preview)，取消恢复全部原值、确认一次撤销。Tab 新绑定、Caps+Tab 切换面板和自动 ENG 尚未启用。

## 项目记录

[项目首页与截图](https://github.com/mianxiu/15100px-menu) · [开发待办与验证证据](https://github.com/mianxiu/15100px-menu/blob/master/TODO.md) · [发行记录](https://github.com/mianxiu/15100px-menu/blob/master/RELEASES.md) · [原 README 历史归档](Readme-archive-2026-10-17)

后续详细功能说明在 Wiki 维护；README 保留简洁介绍、截图与开始使用入口。历史记录中的版本、测试数字和“已交付”属于当时时点，不累加为当前覆盖率。

159／UXP26将颜色和羽化／密度拆成上下独立面板，并修复矢量填充Set不可用；57项真实PS事务通过，实体键鼠与集显电脑仍单列验收。见[实时预览](Mask-preview)。
