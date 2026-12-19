<div align="center">

# Guess [v] · Christmas For You

**一棵可以被你的手势「点亮」的 3D 粒子圣诞树**
4800 颗星芒粒子 · 四种形态 · 摄像头隔空手势 · 照片球飞入 · 纯静态零后端

[![在线演示](https://img.shields.io/badge/DEMO-xmas.guessv.com-c9a227?style=flat-square)](https://xmas.guessv.com/)
![WebGL](https://img.shields.io/badge/WebGL-Three.js-2f7d4f?style=flat-square)
![手势](https://img.shields.io/badge/Gesture-MediaPipe%20HandLandmarker-b08b3a?style=flat-square)
![部署](https://img.shields.io/badge/Deploy-Static%20%2F%20Cloudflare-f38020?style=flat-square)

</div>

---

## 这是什么

一个纯前端的圣诞互动网页：粒子在 WebGL 里组成圣诞树，你把手伸到摄像头前，张开手掌，星光会散开；左手一捏，藏好的照片会从星星里浮出来。

没有后端、不上传任何照片、不需要账号，整份代码就是一堆静态文件，扔到任何静态托管上就能跑。

| 圣诞树形态 | 爱心形态 |
| :---: | :---: |
| ![圣诞树](screenshots/01-tree.png) | ![爱心](screenshots/02-heart.png) |

---

## 功能一览

### 1. 四种粒子形态

底部形态栏可随时切换，切形态时星尘会盘旋着重排，不是硬切。

| 形态 | 画面文案（实测） | 说明 |
| --- | --- | --- |
| ♧ 圣诞树 | THE CHRISTMAS TREE · 让美好，慢慢聚拢 | 默认形态，树顶星 + 挂饰 + 树下倒影 |
| ✧ 星光云 | A SKY FULL OF MEMORIES · 每一颗星，都有故事 | 一片可被「吹散」、可拖动的星尘云 |
| ❋ 圣诞花环 | THE CHRISTMAS WREATH · 把祝福，编成花环 | 环形花环，星光沿环流动 |
| ♡ 爱心 | ALL THE LOVE WE KEEP · 把心意，藏进星光 | 粒子聚成心形 |

### 2. 摄像头手势（MediaPipe HandLandmarker）

点右上「开启手势」并允许摄像头后，右下角出现摄像头小窗，手部骨架实时叠加在画面上，完全隔空操作鼠标都不需要碰。

| 手势 | 效果 |
| --- | --- |
| 右手 **1 指**（食指） | 切换为圣诞树 |
| 右手 **2 指**（食指 + 中指） | 切换为星光云 |
| 右手 **3 指**（+ 无名指） | 切换为圣诞花环 |
| 右手 **4 指**（+ 小指，拇指收在掌心） | 切换为爱心 |
| 右手 **五指张开** | 星光散开，手掌移动可拖动整片星云 |
| **握拳** | 收起当前形态，星尘聚回圣诞树 |
| **双掌拉**开 | 两掌朝前停住后向两侧拉开，展开星云 |
| **双手合十** | 掌心相对指尖朝上合住，星尘盘旋收回圣诞树 |
| 左手 **捏合** | 按缩略图顺序放大展示第 N 张照片，松开归位，再捏看下一张 |

### 3. 照片球

- 页脚「＋ 放入我的照片」可上传 JPG / PNG / WebP，照片会转成 data URI 存进本地配置，**不经过任何服务器**。
- 每次捏合按左侧缩略图顺序展示一张；「设置 → 照片顺序」可重排。
- 照片球数量 1–21 颗可调（「设置 → 光效设置 → 照片球数量」）。
- 点击照片球或缩略图可弹出大图，支持方向键翻页、Esc 关闭。

### 4. 光效与场景细节（设置面板）

- 树身绿色：少量点缀 / 自然绿 / 浓绿
- 树身亮度 50–150%、星云亮度 50–170%
- 柔光光晕 0–150%、星芒闪烁 0–130%（基于 UnrealBloom 后处理）
- 场景开关：树下倒影 / 前景星尘 / 枝头水晶 / 节日挂饰 / 照片枝光 / 轻铃音（交互提示音）
- 一键「恢复默认」

### 5. 摄像头与识别调参

- 多摄像头选择、摄像头小窗开关与尺寸 120–360px（可「隐藏小窗」继续用鼠标控制）
- **交换左右手标签**：手机前置摄像头画面是镜像的，勾选后左右手判定才正确。**页面已内置按摄像头朝向自动判断**（`facingMode === 'user'` 自动勾选），电脑端普通摄像头不会被误勾
- **显示手部骨架**：默认开启
- **捏合灵敏度** 0.15–0.50：判定阈值是「指尖距离 / 掌宽」的比值上限，比值低于阈值即算捏合。**数值越大越灵敏**（0.5 几乎不用捏拢就触发，容易误触；0.15 最严格），默认 0.28
- 实时诊断：设备名、识别帧率（次/秒）、当前手势、实时比值

### 6. 观赏模式

- 「全屏欣赏」进入无 UI 的全屏，仅保留右下角音乐开关，Esc 退出
- 「暂停自转」停止相机自动旋转
- 鼠标：拖动旋转、滚轮缩放；触摸屏单指旋转、双指缩放
- 画质切换：精细画质 / 流畅画质（`high` / `low`）

### 7. 背景音乐

页脚「🔇 音乐 / 🔊 音乐」开关，循环播放、默认暂停、音量 50%。按浏览器自动播放策略，必须由用户手势触发：点击按钮或在点「全屏欣赏」进入全屏时自动起播。

> 出于版权考虑，**仓库不包含音频文件**。如需音乐，请自行放一首 `audio/xmas.mp3`（MP3，建议 < 5 MB），页面会自动读取，不需要改代码。

---

## 本地运行

必须先起一个 HTTP 服务，浏览器只允许 `https` 或 `localhost` 下调用摄像头，双击 `index.html`（`file://`）时手势会失效。

**方式一：Python（零依赖）**

```bash
cd your-folder
python -m http.server 5201
```

**方式二：Node.js**

```bash
npx serve -l 5201 .
```

然后打开 <http://127.0.0.1:5201/>。手机上想体验手势，需要把站点部署到 HTTPS 域名，或用内网穿透给一个 https 地址（同一 WiFi 下 `http://电脑IP:5201` 只能看树、不能开摄像头）。

---

## 部署

整站是纯静态资源，无构建步骤、无 Node 依赖，直接把目录内容上传即可。

**Cloudflare Workers（当前线上方案）**

1. Workers & Pages → 新建静态资源 Worker
2. 把本仓库内容（`index.html` 在根目录）拖进去或 `npx wrangler deploy`
3. 需要自定义域名时绑定子域名即可

免费额度要点：静态资源请求不计入每天 10 万次 Worker 请求、单文件上限 25 MiB、每版本最多 20000 个文件。本仓库最大的文件是 `vendor/mediapipe/wasm/*.wasm`，约 14 MB，在限制内。

**GitHub Pages**

Settings → Pages → Source 选当前分支根目录即可，无需 workflow。

**其他**：Vercel / Netlify / 对象存储 + CDN 均可，唯一要求是站点根路径下这些文件保持原有相对路径。

---

## 目录结构

```
.
├── index.html                 # 页面骨架、设置面板、内联的两段小脚本（左右手自动判断 / 背景音乐开关）
├── christmas.css              # 全部样式（深绿暖金主题、面板、弹窗、全屏规则、响应式）
├── app.bundle.js              # 核心场景与交互（压缩打包，含粒子系统、照片球、面板逻辑）
├── hand-worker.bundle.js      # 手势识别 Worker（MediaPipe 推理调度）
├── custom-config.json         # 站点配置：主题 / 初始形态 / 照片球数量 / 照片（data URI）
├── public/
│   └── models/
│       └── hand_landmarker.task   # 21 关键点手部模型
├── vendor/
│   ├── mediapipe/
│   │   ├── vision_bundle.mjs      # MediaPipe Tasks Vision 运行时
│   │   └── wasm/                  # WebAssembly 推理内核（约 14 MB × 2）
│   └── three/
│       ├── build/                 # Three.js 本地构建（three.module.js / three.core.js）
│       └── examples/jsm/          # OrbitControls、后处理链（Bloom / Composer / ShaderPass 等）
├── audio/                     # 背景音乐目录（见下方说明，仓库不含 mp3）
└── screenshots/               # README 配图
```

依赖全部本地内置，不使用 CDN，因此内网、离线环境也能跑，也不受公共 CDN 被墙影响。

---

## 定制

### 改配置

`custom-config.json`（刷新页面生效）：

```json
{
  "theme": "classic",
  "defaultShape": "tree",
  "lighting": { "photoCount": 7 },
  "photos": []
}
```

| 字段 | 说明 |
| --- | --- |
| `theme` | `classic` 经典松绿暖金 / `ice` 冰雪星蓝 / `rose` 樱花粉金 / `champagne` 鎏金星夜 |
| `defaultShape` | `tree` / `cloud` / `ring` / `heart` |
| `lighting.photoCount` | 照片球数量 1–21 |
| `photos` | 照片数组 `[{ "src": "data:image/jpeg;base64,...", "title": "标题" }]`，留空则使用内置示例照片 |

仓库里的 `photos` 为空数组，页面用的是**内置示例照片**；你自己上传的照片只存在浏览器本地，不会进仓库。

### 改文案与品牌

`index.html` 中直接改：`<title>`、左上角品牌 `Merry X'Mas` + 副标、首页大标题「把回忆，藏进一树星光。」、形态说明文案。`christmas.css` 控制配色与排版。

### 换背景音乐

放文件到 `audio/xmas.mp3` 即可，页面已引用 `/audio/xmas.mp3`。

---

## 技术实现

- **渲染**：Three.js + 自定义粒子系统（Points / ShaderMaterial），`EffectComposer` → `UnrealBloomPass` → `OutputPass` 做辉光；形态切换是把粒子从当前坐标插值到目标采样点，所以看起来像星尘在盘旋重排
- **手势**：`MediaPipe Tasks Vision` 的 `HandLandmarker` 跑在 Web Worker（`hand-worker.bundle.js`）里，避免阻塞渲染线程；21 关键点做手掌开合判定（指尖距离 / 掌宽）、伸指数识别、捏合判定
- **照片**：上传后转 base64 data URI 写入配置，粒子球用 CanvasTexture 贴图，捏合时沿路径放大
- **零后端**：无接口请求，无照片上传，所有状态都在本地

---

## 已知限制

- 摄像头必须 HTTPS 或 `localhost`；`file://` 下无法开启
- 手机前置摄像头是镜像画面，靠 `facingMode` 自动交换左右手；个别 Android 浏览器上报 `facingMode` 为空，若手势左右反了，手动勾选「交换左右手标签」即可
- 音频受浏览器自动播放策略限制，必须一次用户手势（点按钮 / 进全屏）才能出声
- 移动端 GPU 较弱时建议切「流畅画质」，`high` 在低端机可能掉帧
- 微信内置浏览器对外部页面的摄像头与音频策略更严，体验以系统浏览器 / Safari / Chrome 为准

---

## 致谢与声明

- 前端粒子场景模板来自「拾光圣诞」原版工程，本仓库在其基础上做了品牌文案、照片球、背景音乐开关、前后摄像头自动判断等定制，**原始模板版权归原作者所有**，如需商用请自行确认授权。
- 依赖：Three.js（MIT）、MediaPipe Tasks Vision（Apache-2.0）。
- 仓库内示例照片仅为演示用占位图，`photos` 默认留空。
