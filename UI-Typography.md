# UI 文字层级与设计规范

本页面向开发者，说明如何让新增功能沿用同一套文字和控件。语义文字层级从开发版 0.4.255 引入，公开交付状态见[版本页](Versions)。

## 文字按职责选择

| 角色 | 使用位置 |
| --- | --- |
| Body | 正文、图层名、拆分原文和预览 |
| Control | 所有操作按钮、输入、筛选及颜色／羽化数值 |
| Secondary | 提示、文档／任务状态和分组帮助 |
| PresetDimension | 预设尺寸数字 |
| PresetTag／PresetUnit | 用户已确认的预设标签与单位例外 |

原生统一从 `native/MenuTypography.h` 取字体；面板使用共享控件，不能直接取固定缓存字体或局部缩放。测量、绘制和命中使用同一指标。

后台从 `frontend/src/admin.css` 的语义变量取字号、行高、字重与留白。窄窗口改布局，不逐页面缩字或追加局部配色。

## 新功能必须怎么做

1. 先阅读 UI-GUIDE 和文字规范，选择已有角色与共享控件。
2. 保留已确认的锚点、鼠标定位、输入／焦点和取消行为。
3. 如确实需要新角色，先更新共享定义和规范，再增加相应契约检查。
4. 构建与 GitHub UI contract 必须通过，并按影响范围核验实际外观和操作。

原生、前端和冻结打包均有相关构建检查；静态门禁不能代替实屏验收。

[完整文字审计与尺寸表](https://github.com/mianxiu/151500px-menu/blob/master/docs/UI-TYPOGRAPHY.md) · [共享 UI 指南](https://github.com/mianxiu/151500px-menu/blob/master/docs/UI-GUIDE.md) · [开发说明](Development)
