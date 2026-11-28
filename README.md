# HumScore · 哼谱

把哼唱、敲击节奏和逐音音高转写成五线谱/简谱的浏览器应用。

**单文件、离线、无外部依赖。** 打开 `index.html` 即可使用。

[在线试玩](https://silentmorningche.github.io/HumScore/) · [下载单文件](index.html)

![界面预览](preview.png)

## 功能

- **直接哼唱**：从第一个有效音开始记谱，停止后可继续录音。
- **分步录入**：先拍节奏，再逐音唱音高。每个音想唱多久都行，时值由节奏决定。
- **继续录入**：两种模式都支持从当前末尾追加。
- **无音高**：跳过音高，用 C4 占位，适合先检查节奏。
- **手动逐音音高**：麦克风持续录音，按 `Space` 或点垫子切到下一个音。
- **五线谱 / 简谱**：调号、拍号、升降号、连桁、附点、连音线、八度点等。
- **试听定位**：黑色播放线持续移动；点击音符跳转；进度条可拖动。
- **钢琴试听**：钢琴式合成音色，长音按谱面时值持续。
- **导出**：MIDI（Acoustic Grand Piano）、MusicXML、打印/PDF。
- **默认**：C 大调、120 BPM、八分音符。

## 使用

1. 用最新版 Chrome / Edge 打开 `index.html`。
2. 允许麦克风权限。
3. 在左侧选择录入方式：
   - **直接哼唱**：开始录音 → 哼唱 → 停止。
   - **分步录入**：拍节奏 → 完成节奏 → 逐音唱音高 → 完成。
4. 试听，或导出 MIDI / MusicXML / PDF。

> 麦克风需要安全上下文。直接打开本地文件通常可用；如果被浏览器阻止，请用 `http://localhost` 或 HTTPS 访问。

## 键盘

- **没有输入框/控件选中时**
  - `Space`：试听 / 停止。
  - `Enter`：触发左侧当前主按钮。
- **选中节奏垫或音高垫时**
  - `Space`：敲击 / 切到下一个音。
  - `Enter`：触发左侧主按钮（如完成节奏）。
- 输入框、下拉框、曲名编辑等处于焦点时，保持原生行为。

## 本地运行

```bash
# 直接打开
start index.html

# 或起一个本地静态服务器
python -m http.server 8000
```

然后访问 `http://localhost:8000/`。

## 发布到 GitHub Pages

1. 在 GitHub 新建仓库 `HumScore`。
2. 上传 `index.html`、`README.md`、`LICENSE`、`preview.png`。`.nojekyll` 可选。
3. 进入 **Settings → Pages**。
4. Source 选择 **Deploy from a branch**，分支 `main`，目录 `/ (root)`。
5. 保存后访问 `https://silentmorningche.github.io/HumScore/`。

如果仓库名不同，请替换上面的 Pages 地址。

## 目录

```text
index.html       单文件应用
preview.png      README 预览图
LICENSE          MIT
README.md
.nojekyll        GitHub Pages 静态部署
```

## 已知限制

- 仅支持单声部，不识别和弦或复调。
- 分步音高需要手动按 `Space`/点垫子逐音切换，不支持只重录某一个音。
- 无音高模式的谱面和 MIDI 用 C4 占位，不是打击乐谱。
- 试听是合成钢琴，不等同于 MuseScore 的采样音源。
- 自动记谱不是精修排版，复杂节奏可能需要导出后在 MuseScore 等软件中微调。

## 作者与协作

- 作者 / ID：**silentmorningche**
- AI 协作：**DeepSeek Harness（deepseek-flash）**
- 需求、产品方向、试听判断与验收：silentmorningche
- 代码实现、调试、交互整理与文档：DeepSeek Harness（deepseek-flash）

## License

[MIT](LICENSE) © 2026 silentmorningche
