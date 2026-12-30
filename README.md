# fustuaffdiv

江苏警官学院「学工系统」请假流程页面复刻 + 请假信息编辑器。

线上：https://yuhengliuleo.github.io/fustuaffdiv/

## v3.0（2026-12-30）

- 新增「科技向善」欢迎页 `index.html`：乔布斯语录 + 「我同意一切后果由我本人承担」高亮按钮，点击进入编辑器
- 编辑器独立为 `editor.html`（原 `index.html` 内容不变）
- 复刻三级页面流程：`home.html`（e学工 · 我的应用）→ `leave.html`（我的请假）→ `detail.html`（请假信息查看），均支持左上角返回上一级；另有 `add.html`（请假申请）
- 「我的请假」列表：第一条为编辑器生成的记录，其后为同姓名的周末假记录（10 条，状态轮换）
- 还原企业微信黑色顶部导航栏（返回箭头 / ✕ / 标题 / ···）
- 修复：iOS Safari 深色模式（color-scheme）、`<base>` 导致的 404、iOS 日期解析导致「请假天数」为 0、底部按钮过高
- 全部页面自包含（CSS / 图片 / 字体内联），无外链资源

v2.0: https://www.icloud.com/shortcuts/4ab12d18befa42f4888a78389c5a1979
v1.0: https://www.icloud.com/shortcuts/8660e1030382499ea9380905da0dbafa
