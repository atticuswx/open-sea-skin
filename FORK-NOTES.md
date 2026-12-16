# open-sea-skin 本地修改（1.2.8）

基线：npm `open-sea-skin@1.2.6`（上游仓库 d-dev0101/open-sea-skin，v1.2.7 的 npm 包同结构）。
目标：把皮肤设置从“侧边栏设置按钮旁的悬浮按钮 + 悬浮面板”迁移到 **DeepSeek Harness 设置对话框**内。

## 改动

- `plugin/client.js`
  - 新增 `settings.section` 注册（id `open-sea-skin`，标签“海洋皮肤 / Open Sea Skin”，按页面语言切换），
    渲染 React 设置页：波浪大小、日光、玻璃不透明度、启用皮肤、自动昼夜循环、恢复默认。
  - 皮肤核心控制器新增 `subscribe()` / `update()` / `reset()`，React 页面与皮肤状态双向同步；
    存储仍使用原 `localStorage` 键（`ossEnabled` / `ossSea` / `ossTime` / `ossGlass` / `ossAutoCycle`），
    已有用户设置不丢失。
  - `applyEnabled()` 不再挂载旧悬浮按钮/面板（`mountUi()` 保留为未使用的死代码），
    海洋 iframe 与玻璃样式注入逻辑保持不变。
  - 文件头仍保留 “GENERATED” 标记；该文件原本由 `shared/skin-core.js` 生成，
    本次直接修改生成产物，后续合并上游时注意重建差异。
- `package.json`
  - version → `1.2.8`
  - `dsh.client.inject` 增加 `@deepseek-ai/dsh-client-ui-settings`（`settings.section` 契约所属包）。
- Host 半区（`plugin/index.js`、`native-dist/**`、`cordis.patch.yml`）未改动。

## 安装位置

已以本地目录方式安装到 web profile：

```jsonc
"open-sea-skin": "link:/Users/g000140/Documents/dsh-plugins/open-sea-skin"
```

安装通过 DSH 插件管理器完成（bundle `open-sea-skin` 已选中，Host 行 `include:open-sea-skin` 为 active）。
更新上游后如需重新合并：在此目录重放 `plugin/client.js` 改动后，用插件管理器重新安装即可。

## 验证

- 隔离 profile 实例（相同 profile 配置 + 同一 `node_modules`）真实 Chromium 打开 GUI：
  **设置 → 海洋皮肤** 出现并渲染 3 个滑杆 + 2 个开关 + 恢复默认；页面内不再存在
  `#__open-sea-skin-btn__` / `#__open-sea-skin-panel__` 悬浮元素；海洋背景 iframe 与玻璃样式仍在。
- 截图：`../open-sea-skin-settings-verify.png`。
- 主 profile：`open-sea-skin` 已从 npm 1.2.6 切换为本目录 1.2.8，Host 路由 `/open-sea-skin/skin.html` 返回 200。
- 客户端为浏览器模块：刷新页面后生效（HMR 可能已自动推送，若设置里未见“海洋皮肤”请刷新一次）。
