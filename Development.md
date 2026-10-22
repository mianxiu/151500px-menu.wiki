# 开发

## 新功能必须复用的 UI 契约

本节是当前实现入口；下方带版本号的内容是历史记录。位置／交互按最新用户决定，不能从旧记录恢复已废弃布局。

- 新增原生面板使用 `native/*Panel.h`，在绘制范围内使用 `MenuControls::PanelStyle`，从现有 `menuFonts[0]` 取得正文；按钮、输入和筛选分段使用 `MenuControls::button/input/segments`。不在面板里直接拼默认 ImGui Button／Selectable／InputText，不另设字体、圆角、描边或颜色值。
- Caps 与工具面板共同使用 `MenuControls::surface/outline/segment`。度量唯一入口是 `MenuUiMetrics.h`／Figma 指标，颜色来自当前 PS 主题，阴影唯一入口是 `MenuShadow.h`。当前控件高24、文字内边距9、面板及常规间距6、边框1、圆角4逻辑单位，均按 DPI 缩放。
- 同一排筛选项用共享圆角外框和内部直线分隔；空间不足按整段换行，不恢复下拉。输入／按钮同高，键盘导航、真实命中、分隔线取消、禁用和焦点保护同步验证；视觉状态不能扩大执行范围。
- 新控件先补到共享组件，再供功能调用；确需新视觉规则时，更新组件、此契约和测试，一起核验 Caps 与工具面板。不要在具体功能文件追加覆盖补丁。旧颜色编辑等专用几何按改动需要迁移，不借统一样式移动已验收锚点。
- `tools/build-menu-host.ps1` 构建前运行 `tests/test_menu_ui_contract.py`，自动检查所有 `*Panel.h` 不绕过共享控件、不写本地样式／颜色；原生自测核验输入／按钮尺寸与字体、样式恢复、筛选点击、分隔线及禁用。静态契约不能代替视觉检查，当前主题同时查看 Caps、查找、有结果／空／运行／错误，改配色时补充受影响明暗主题。
- 新面板／组件交付必须包含实际入口版本及组件一致性；保留鼠标附近定位、PS边界、F／Shift+F、输入／焦点、忙碌、取消和失鲜结果保护。模拟、自测、离屏预览和真实 PS 实屏分别记录。



## 253实际交付（2026-10-23）

253／UXP0.3.65已切换本机：查找／拆分复用Caps共享控件与主题；修正上移／下移底部多出的6单位边距，移除画布菜单遗留排序文字项及隐藏命中，启用Windows输入法定位、新汉字补字，并修复重开查找带回旧文字。后台图层搜索／文本工具页面已移除，PS内单独F查找和Caps拆分保留。投影沿用250的平滑缓存纹理，替代分层描边。570回归、43项前端测试、低CPU原生矩阵、冻结启动重启及实际入口／dist／组件核验通过；PS未重启，原稿／配置／历史未知保持。公开Release仍230。

570项Python回归包含真实SetWindowPos可见内容、连续三轮中文WM_IME_CHAR输入／关闭重开（新会话空条件）、画布／图层hover分流、输入／焦点／取消、忙碌和失鲜保护；双逻辑处理器／Below Normal原生完整矩阵、当前浅灰大字号CPU／GPU预览通过。共享UI另查深色主题对比。43项Node前端测试及Vite构建通过（最终前端与251测试代码相同）；旧Caps测试夹具缺少readLayerEffects，已补真实依赖与图层ID读回，保留首次3项失败记录。EXE启动／重启、Windows版本、运行入口／dist及嵌入菜单／热键／网页资源一致。253实际服务低CPU／正常两轮：自动全结果、中文筛选为3项、空结果、PS窗口边界、关闭及不改历史／选择通过。原稿／选择／历史、用户配置、PS／UXP会话及195历史未知记录均保留，测试临时文档收尾、CPU恢复，无当前pending。

250正常配置两次实屏测试分别因焦点变化／截图前台条件失效而停止，保留记录。251低CPU中文测试通过，正常重开后保留旧查询导致空结果并有界停止；独立原生复现确认后，253按菜单会话隔离输入ID，未重发任何未知修改任务。首次独立复现夹具未启用status能力，未产生搜索请求，补齐夹具后复现251、验证253。

253最终实屏核验补正画布路由：画布／通用菜单底部仅c/v/f/w/s，不显示组内／文档排序与上移下移；绘制、命中、原生发送和后台可见菜单检查同步拦截，关闭菜单后的独立快捷键规则保持。原生完整矩阵同时遍历两种非图层菜单及六项排序命令。

实体拼音组合／候选词点击、实体F／Shift+F／Caps与拖动、原低配及其他PS版本尚未完成；当前实屏字符消息与接口验收不能替代这些项目。浏览器自动化因启动器0x80070020不可用，后台以构建及实际服务静态资源哈希验收。

证据：`.runtime/tests253-delivery.log`、`frontend251.log`、`native253-low.log`、`reopen251-events.json`／`reopen253-events.json`、`panel253-live`、`tray253/report.json`、`runtime253-verified.json`。原始证据不含在发行包中。



上游构建选项：[Dear ImGui imconfig.h](https://github.com/ocornut/imgui/blob/docking/imconfig.h)，MinGW默认不启用Windows IME处理，需要显式开启并链接imm32。

Windows下安装Python、Node与C++构建环境后，在仓库运行：

```powershell
.\start.ps1
.uild-exe.ps1
python -m unittest discover -s tests
npm --prefix frontend test
```

构建成功后还须核验实际运行入口、插件加载版本及对应PS行为。

[项目结构](https://github.com/mianxiu/15100px-menu/blob/master/docs/DIRECTORY.md) · [构建脚本](https://github.com/mianxiu/15100px-menu/blob/master/build-exe.ps1)
