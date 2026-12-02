# xiao-epaper-web

在线网页工具：把普通图片转换成 [Seeed XIAO nRF54LM20A + NFC ePaper](https://wiki.seeedstudio.com) 可显示的数据，并直接通过手机 NFC 写入墨水屏。

- **在线地址**：<https://lsw031105guge-bit.github.io/xiao-epaper-web/>
- **支持面板**：2.13" 黑白（256×122，1-bit）/ 2.13" 四色（GDEY0213F51，2bpp）
- **写入方式**：① 安卓手机 Chrome/Edge 网页直接写入（Web NFC） ② 复制 HEX 文本到 NFC Tools 写入（备选，iOS 也用这条）

## 功能

1. 上传图片 → 自动裁剪到面板尺寸 → 灰度 → 二值化 / Dithering
2. 生成 XEPR 协议帧（`application/x-xiao-epaper` MIME 记录）
3. 两种写入路径：
   - **Web NFC 直写**：安卓 Chrome/Edge 一键写入整帧到 XIAO
   - **文本分段写入**：四色大图（约 8 KB）超单次 NFC 文本预算时，拆成 `XEPR2A|…` / `XEPR2B|…` 两段，配合 NFC Tools 各写一次；黑白小图可用单段 `XEPR1|…`
4. 可下载 `.bin` 二进制

---

## 安卓手机网页直接写入（Web NFC）

这是最省事的路径：网页转换好图片后，点「写入到 XIAO（Web NFC）」，把手机顶部贴到 XIAO 的 NFC 线圈，几秒写完，墨水屏自动刷新。

### 环境要求

- **安卓手机**（Android 12 及以上更需要注意系统权限）
- **Chrome 或 Edge** 浏览器。其它浏览器不行：
  - ✅ Chrome / Edge（Chromium 内核，支持 Web NFC）
  - ❌ Firefox、iOS Safari（iOS 系统级不支持 Web NFC）
  - ❌ 夸克 / UC / QQ浏览器 / 百度 / 华为浏览器等魔改 Chromium，通常阉割了 Web NFC，不可靠
  - ❌ **微信 / 钉钉内置浏览器**（WebView），不支持。从这些 App 点链接默认走内置浏览器，必须「在浏览器中打开」跳到 Chrome/Edge

### 必须打开的三项权限（按顺序检查）

> 报错 `Failed to execute 'write' on 'NDEFReader': NFC permission request denied` 就是这三项里有没开的。

**① 安卓系统权限：附近的设备（Android 12+ 必须）**

NFC 在 Android 12+ 归到「附近的设备」权限组，没给浏览器授权则 Web NFC 一定被拒。

`系统设置 → 应用 → Chrome（或 Edge）→ 权限 → 附近的设备 → 允许`

**② 系统 NFC 开关**

下拉通知栏 → 确认 **NFC** 图标已开启。

**③ 站点 NFC 权限（首次写入时弹窗）**

打开本页 → 点「写入到 XIAO」→ 浏览器弹出 NFC 授权框 → 点**允许**。

如果之前误点过「阻止」，之后不再弹窗、直接失败，需手动改回：

`地址栏左侧 🔒（或 i）→ 站点设置 → NFC → 允许` → 回页面刷新重试。

### 写入步骤

1. 用 Chrome 或 Edge 打开 <https://lsw031105guge-bit.github.io/xiao-epaper-web/>
   - 不要用微信内置浏览器；如果在微信里点进来的，右上角 `···` → 「在浏览器中打开」
2. 选面板型号（2.13" 黑白 / 四色）→ 上传图片 → 自动转换
3. 点「写入到 XIAO（Web NFC）」
4. 首次会弹 NFC 授权框，点「允许」
5. 把手机**顶部 NFC 线圈**贴到 XIAO 的线圈位置，保持不动
6. 黑白屏几秒写完即刷新；四色屏写完后全刷约需 20–25 秒，期间保持供电不要断开

### 常见报错与处理

| 报错 | 原因 / 处理 |
|------|------|
| `NFC permission request denied` | 上面三项权限有没开的；最常见是「附近的设备」没给，或站点 NFC 被记成「阻止」 |
| 60 秒未写入 / 已取消 | 手机没贴到 XIAO 线圈、系统 NFC 没开、或写四色大图超时——把手机贴紧后重试 |
| 当前浏览器不支持 Web NFC | 用的不是 Chrome/Edge，或在内置 webview 里，换 Chrome/Edge 打开 |
| 当前页面不是 HTTPS | 不应发生在 GitHub Pages 上；若本机调试请用 https 或 localhost |

> 网页会在点写入前自动预检 NFC 权限状态，若已被记成「拒绝」会直接给出排障指引，不用每次撞 60 秒超时。

---

## 备选：NFC Tools 文本写入（iOS / 不支持 Web NFC 时）

四色大图约 8 KB，超单次 NFC 文本预算，网页会把帧拆成 `XEPR2A|…` 和 `XEPR2B|…` 两段：

1. 复制 A 段 → NFC Tools → 写入 → 添加记录 → 文本 → 写入一次
2. 再复制 B 段 → 同样写一次
3. B 段写完后屏幕开始全刷（顺序颠倒亦可）

黑白小图可直接用单段 `XEPR1|…` 文本写入。

---

## 固件侧

网页写入的 MIME 记录 `application/x-xiao-epaper` 由 XIAO 固件 `xepr_from_ndef()` 的 `NDEF_TNF_MEDIA` 分支解析，收到完整 XEPR 帧后直接解码刷新。固件源码见本仓库的姊妹工程 `writable_ndef_msg_1/`。

## 部署

本仓库为 GitHub Pages 源，`main` 分支的 `index.html` 即线上页面。推送到 `main` 即自动部署。
