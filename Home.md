# Photoshop Menu 使用说明

164／UXP31候选已切换最终实际入口，自动版本自检、异常留证和后台提示／导出／已读可用，未发布。低CPU及正常资源各6项真实PS兼容草稿事务通过，一次撤销、过期目标拒绝、路径与图层顺序已核验；不代表实时预览通过。旧版实时预览尚未完成，24.1+路径待对应宿主验收。MXC故障在没有本项目插件时仍随PS运行复现；同权限备用配置的新CLI探针已通过，桌面界面工具需正常重启Codex后核验。正式Release仍159。详见[自动版本自检](Version-health)和[验证状态](Mask-preview)。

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
- [版本变化自动自检](Version-health)：版本／能力变化后只读留证、后台提示与报告导出。
- [副屏低干扰测试](Quiet-testing)：低配优先、短批次和资源恢复；不等同真实集显或低内存电脑。

159交付时核验的主程序为 v0.4.159，内置／安装／PS 加载插件为 UXP 0.3.26；当前候选状态见本页开头。本机 PS 24.0.1 的事务验证与原生／浏览器测试不代替实体 Caps／鼠标及其他电脑验收。故障 i5／PS24.2 连续使用和另一台 Win10／PS2024 加载仍待对应电脑复测。

158／UXP25起[填充／描边与蒙版实时预览](Mask-preview)，取消恢复全部原值、确认一次撤销。Tab 新绑定、Caps+Tab 切换面板和自动 ENG 尚未启用。

## 项目记录

[项目首页与截图](https://github.com/mianxiu/15100px-menu) · [开发待办与验证证据](https://github.com/mianxiu/15100px-menu/blob/master/TODO.md) · [发行记录](https://github.com/mianxiu/15100px-menu/blob/master/RELEASES.md) · [原 README 历史归档](Readme-archive-2026-10-17)

后续详细功能说明在 Wiki 维护；README 保留简洁介绍、截图与开始使用入口。历史记录中的版本、测试数字和“已交付”属于当时时点，不累加为当前覆盖率。

159／UXP26将颜色和羽化／密度拆成上下独立面板，并修复矢量填充Set不可用；57项真实PS事务通过，实体键鼠与集显电脑仍单列验收。见[实时预览](Mask-preview)。
