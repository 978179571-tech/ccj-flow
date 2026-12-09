# CCJ Flow — 个人定制化 Google Flow 轻量素材引擎

基于开源插件 [`WeZZard/antigravity-flow`](https://github.com/WeZZard/antigravity-flow) 延伸打造的**轻量级个人 Google Flow 出素材 Plugin**。

它不取代、也不重复造轮子——完整保留 `antigravity-flow` 的全部原生能力（浏览器操作、`Scenes` 拼接/延展、`Tools` 创意工具、官网改版 `flow-sync` 巡检），在此之上叠加了一套高度凝练的个人化出图与生视频习惯：
- **纯文本顺滑对齐**：不弹选项框打断思路；
- **纯中文真实感提示词**：追求真实物理光影、自然材质纹理与解剖学级手部动作，杜绝廉价 AI 塑料味；
- **3 条智能出素材通道**：
  - **通道 1 · 纯生图（极速挑图）**：默认 **`Nano Banana 3`** + `Thinking: High` + `x2` 直接出图拼编号联系表挑图（0 积分直接跑，若需耗积分先报备）；
  - **通道 2A · 带产品/强可控生视频**：纯文本总表确认 → 0 积分首帧把关 → 整批自动跑 `Video → Ingredients`（参考图 1=审定首帧，参考图 2~N=高清多角度/手持产品原图）+ `Omni 1.2 Flash (720p · 4s/6s · x1)` + `1080p Upscaled`（0 积分下载）；
  - **通道 2B · 无产品纯空镜/单条简单镜头**：允许跳过首帧直接用 `Frames` / `Text to Video` 快出；
- **务实抽帧审核与规范归档**：核心文字 100% 清晰零错字、极小字自然柔和放行、禁静态图扫光兜底、单镜最多自动重抽 2 次；按 `01_镜头简称_首帧.jpg` / `01_镜头简称.mp4` 归档到指定目录并附联系表与积分明细。

---

## 流程总览

```mermaid
flowchart TD
    A["明确出素材目标（自由支持 9:16 / 16:9 / 1:1 / 3:4）<br/>按「主题-YYYYMMDD」新建 Flow 项目"] --> B{"任务类型分流"}
    B -->|通道1: 纯生图| C["Nano Banana 3 + Thinking: High (x2 · 核对实时积分)<br/>出图下载 1K 拼联系表挑图/重抽"]
    C --> G["按 01_镜头简称_首帧.jpg 归档交付"]
    B -->|通道2A: 带产品/强可控视频| D["纯文本确认中文提示词总表 + 挂图顺序 + 预算<br/>→ 0积分首帧验收"]
    D --> E["整批自动跑 Video→Ingredients + Omni 1.2 Flash 720p<br/>参考图1=首帧, 参考图2~N=高清原图 · 1080p免费下载"]
    B -->|通道2B: 无产品空镜/简单单镜| F["确认提示词与预算后跳过首帧<br/>Frames / 文生视频快出 Omni 1.2 Flash 720p"]
    E --> H["FFmpeg 抽帧放大务实审核<br/>不达标定向重抽(最多2次) · 禁静态图兜底"]
    F --> H
    H --> I["发原片验片表确认 → 归档 01_镜头简称.mp4<br/>+ 审核联系表 JPG + Flow 积分明细"]
```

---

## 安装与跨设备启用（1 分钟）

### 前置依赖
- **Antigravity**（内置 `browser` 子代理）
- **前置插件**：[`WeZZard/antigravity-flow`](https://github.com/WeZZard/antigravity-flow)（请先安装并在 Antigravity 内置浏览器登录一次 `https://flow.google.com/`）
- **FFmpeg**（用于下载视频后自动抽帧制作审核联系表）

### 安装 `ccj-flow`

#### Windows（PowerShell）
```powershell
git clone https://github.com/978179571-tech/ccj-flow.git
$target = Join-Path $HOME ".gemini\config\plugins\ccj-flow"
New-Item -ItemType Directory -Force $target | Out-Null
Copy-Item .\ccj-flow\plugin.json, .\ccj-flow\README.md $target -Force
Copy-Item .\ccj-flow\assets, .\ccj-flow\skills $target -Recurse -Force
```

#### macOS / Linux
```bash
git clone https://github.com/978179571-tech/ccj-flow.git
TARGET="$HOME/.gemini/config/plugins/ccj-flow"
mkdir -p "$TARGET"
cp -f ccj-flow/plugin.json ccj-flow/README.md "$TARGET/"
cp -R ccj-flow/assets ccj-flow/skills "$TARGET/"
```

---

## 常用开单 Prompt

1. **直接 0 积分批量生图挑图**
   > 用 `ccj-flow` 基于 `<素材目录>` 里的产品正视图，帮我直接出 3 组 9:16 高真实感自然光棚拍首帧，拼编号联系表给我挑，挑中后归档到 `<输出目录>`。

2. **多参考图精准还原产品生视频（路线 B）**
   > 用 `ccj-flow` 基于 `<素材目录>` 里的多角度原图，帮我生成 4 条 9:16 电商产品展示视频素材（归档目录 `<输出目录>`）。请先纯文本和我对齐提示词总表、挂载顺序与积分预算。

3. **无产品高真实感空镜快出**
   > 用 `ccj-flow` 快出 2 条 4s 9:16 高真实感清晨阳光书桌与咖啡生活空镜，不用先出首帧，确认提示词与积分后直接生成并抽帧验片归档到 `<输出目录>`。

---

## 致谢与协议

- 底层 Google Flow 浏览器交互生态致谢开源项目 [`WeZZard/antigravity-flow`](https://github.com/WeZZard/antigravity-flow)。
- 本项目基于 [MIT License](LICENSE) 开源。
