# xiao-epaper-web（已归档，已合并）

> ⚠️ **本仓库已于 2026-12-02 合并到主仓库 [`NFC-epaoer-display-produce-code`](https://github.com/lsw031105guge-bit/NFC-epaoer-display-produce-code) 的 `docs/` 目录，不再维护。**
>
> 仓库已归档只读。线上旧地址 <https://lsw031105guge-bit.github.io/xiao-epaper-web/> 保留为自动重定向页，跳转到新地址。

## 迁移后的新地址

- **网页工具（在线）**：<https://lsw031105guge-bit.github.io/NFC-epaoer-display-produce-code/>
- **固件介绍页**：<https://lsw031105guge-bit.github.io/NFC-epaoer-display-produce-code/firmware.html>
- **主仓库源码**：<https://github.com/lsw031105guge-bit/NFC-epaoer-display-produce-code>

合并后的内容、使用说明、安卓 Web NFC 写入权限与修改记录，全部见[主仓库 README](https://github.com/lsw031105guge-bit/NFC-epaoer-display-produce-code#readme)。

## 合并原因

固件与网页工具通过 XEPR 协议耦合，分两个仓库维护增加同步成本，合并为一个仓库更清晰。网页工具源码现位于主仓库 `docs/index.html`，GitHub Pages 从 `docs/` 目录部署。

---

*以下为合并前的历史说明，保留备查。*

---

# xiao-epaper-web（合并前）

在线网页工具：把普通图片转换成 [Seeed XIAO nRF54LM20A + NFC ePaper](https://wiki.seeedstudio.com) 可显示的数据，并直接通过手机 NFC 写入墨水屏。

- **在线地址**：<https://lsw031105guge-bit.github.io/xiao-epaper-web/>（已重定向到新地址）
- **支持面板**：2.13" 黑白（256×122，1-bit）/ 2.13" 四色（GDEY0213F51，2bpp）
- **写入方式**：① 安卓手机 Chrome/Edge 网页直接写入（Web NFC） ② 复制 HEX 文本到 NFC tools 写入（备选，iOS 也用这条）
