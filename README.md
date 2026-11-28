<div align="center">

<img src="https://img.shields.io/github/v/release/xiaoyu-hue/Nymir?style=for-the-badge" alt="release">
<img src="https://img.shields.io/github/last-commit/xiaoyu-hue/Nymir?style=for-the-badge" alt="last commit">
<img src="https://img.shields.io/badge/license-AGPL--3.0-22c55e?style=for-the-badge" alt="license">
<img src="https://img.shields.io/badge/docs-CC%20BY--NC--SA%204.0-8B5CF6?style=for-the-badge" alt="docs-license">
<img src="https://img.shields.io/badge/tests-319_passing-2ea44f?style=for-the-badge" alt="tests">
<img src="https://github.com/xiaoyu-hue/Nymir/actions/workflows/test-gate.yml/badge.svg" alt="CI">
<img src="https://github.com/xiaoyu-hue/Nymir/actions/workflows/osv-scanner.yml/badge.svg" alt="OSV-Scanner">
<img src="https://github.com/xiaoyu-hue/Nymir/actions/workflows/deploy.yml/badge.svg" alt="Deploy">

**[English](./README.en.md) · 中文**

# ✦ Nymir · 树洞

> ⚠️ **重要提示**：本项目由 AI 辅助开发，作者为零编程基础的个人开发者。代码尚未经过专业安全审计，**不建议用于真实敏感场景**（如高风险通信、重要数据存储等）。如需用于此类场景，请先自行进行专业安全评估。

**P2P 匿名聊天 · 阅读即焚 · 本地优先**

> *你的数据存于你自己的设备。隐私优先，本地存储。*

<br>

**[🔗 在线体验（Cloudflare Pages 主站）](https://nymir.pages.dev/) · [镜像副站（GitHub Pages）](https://xiaoyu-hue.github.io/Nymir/)**

[![React](https://img.shields.io/badge/React_19-61DAFB?logo=react&logoColor=white&style=flat-square)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript_6-3178C6?logo=typescript&logoColor=white&style=flat-square)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite_8-646CFF?logo=vite&logoColor=white&style=flat-square)](https://vite.dev)
[![Trystero](https://img.shields.io/badge/Trystero-P2P-FF6B35?style=flat-square)](https://github.com/dmotz/trystero)
[![WebRTC](https://img.shields.io/badge/WebRTC-加密通信-0F9D58&style=flat-square)](https://webrtc.org)

</div>

---

## ✦ 什么是 Nymir？

在数据被广泛收集和分析的时代，**隐私**正变得越来越珍贵。

Nymir 是一款**基于 P2P 的匿名即时通讯工具**。消息通过 **WebRTC 端到端加密**直接在用户设备之间传输，数据存储在你自己的浏览器中。无云端服务器，无账号体系，无需注册。

消息可以设置为**阅读即焚** — 被查看后可选择自动销毁，减少留存。

### ⚠️ 关于「去中心化」的准确说明

Nymir **不是完全去中心化**的。数据存储与消息传输是本地/P2P；Peer 发现依赖 MQTT / Nostr / WebTorrent 信令（三策略冗余，挂掉部分仍可用）。默认使用一组公共节点，**你可以在「信令设置」里换成自建或自选的节点**（见 [ADR-009](./docs/adr/0009-self-hosted-signaling-and-oob-verification.md)）。

更准确的定位是：**无业务服务器 + 本地优先 + P2P 通信**。

### 一条消息的旅程

发送时：明文 → AES-256-GCM 加密 → Ed25519 签名 → 通过 P2P 通道发出。
接收时：验签 → 解密 → 字段加密后写入本地 IndexedDB。
加密和签名都在你的浏览器里完成，中间节点（包括公共信令）只能看到密文和签名，看不到明文。

---

## ✦ 安全与隐私

### 安全特性

- ✅ **会话消息端到端加密** — X25519 密钥协商 + AES-256-GCM（建连/信令阶段除外，见已知局限）
- ✅ **弱前向保密** — 每次会话额外生成一次性临时 X25519 密钥参与派生会话根密钥，临时私钥断连即丢弃；长期静态私钥泄露无法解密已启用临时密钥的历史密文（仍**不是**强前向保密，边界见 [ADR-008](./docs/adr/0008-ephemeral-forward-secrecy.md)）
- ✅ **每消息密钥** — HKDF 按消息派生，不同消息密钥不同
- ✅ **密文签名（encrypt-then-sign）** — Ed25519 签密文，验签失败不展示
- ✅ **签名失败可见** — 气泡明确标示，不静默展示
- ✅ **带外安全码核对** — 聊天页右上角盾牌显示双方共同的 15 位数字 + 7 emoji，可通过另一条渠道核对以识别中间人；核对后钉住，公钥再变自动红色警告
- ✅ **建连前离线核对** — 新增「带外核对」入口：导出自己的身份串（`nymir1:…`，只含公钥）发给对方，或粘贴对方的串立刻算出安全码。**无需对方在线、无需加入房间**，可以先核对身份再建连
- ✅ **信令节点可自配** — 三套策略的 relay 地址与冗余数均可在设置中修改并持久化，支持自托管
- ✅ **P2P 直连** — 会话消息不经业务云端存储
- ✅ **本地存储加密** — IndexedDB 字段级加密（AES-256-GCM，PBKDF2 60 万次迭代派生密钥，v4 per-install 随机盐）
- ✅ **持久化身份** — 刷新页面后加密身份不变，TOFU/安全码核对长期有效（v4 起）
- ✅ **阅后即焚** — 可配置
- ✅ **加密备份（V3）** — AES-256-GCM，备份文件自带随机盐，换设备可恢复

### 安全注意事项

- **首次见面信任（TOFU）**：第一次交换公钥时，中间人抢先注入假公钥，协议无法单凭自身识破。**请主动点盾牌核对安全码**——核对是用户可选行为，不核对则等同于裸奔
- **密码至少 10 位**：锁屏密码用于派生加密密钥，太短会被离线暴力破解
- 阅后即焚无法防止对方截图或复制
- **忘记锁屏密码**可能永久无法打开本地加密数据（备份文件也需同一密码恢复）

### 已知局限

- **Peer 发现依赖信令** — 信令侧可能观察连接元数据；已通过多信令冗余缓解（MQTT 5 broker + Nostr 8 relay + WebTorrent 5 tracker，v1.5.0），且**节点地址可自配 / 自托管**，改用自建节点即可消除对公共服务的依赖
- **信令/建连阶段不是端到端加密通道**
- **Nostr 协调元数据明文** — Nostr 策略下 rendezvous 由 Trystero 明文经 relay 转发，relay 可见协调元数据；自建 relay 可缓解，端到端加密的 rendezvous 需 fork Trystero，当前未实现
- **无服务端离线收件箱**
- **自动密钥轮换依赖对端在线** — **可验证密钥轮换**（签名衔接协议：换钥用旧签名私钥签名新公钥，对端验签通过才 re-pin，见 [ADR-007](./docs/adr/0007-verifiable-key-rotation.md)）已启用：显式 API + UI 入口（手动轮换，v1.3.0）与自动轮换策略（每 100 条消息触发，对端在线时轮换，v1.4.0）；对端离线时自动轮换延迟至在线后补触发
- **假名与设备绑定有限**
- **双端实时依赖浏览器与 NAT**
- **流量混淆强度有限** — 噪声间隔已随机化（8–28 秒）、长度已随机化（24–512 字节）；打破了固定特征，但**字节总量与统计时序仍可被认真流量分析识别**，**不能**对抗有能力的对手（彻底混淆需远端代理，纯浏览器不可行）
- **ping/pong 监控消息不加密** — 连接质量心跳间隔已随机化（3.5–7 秒）且明文走 P2P 通道（仅时间戳），不泄露内容但泄露在线元数据

### 不适合什么场景

诚实说，Nymir 不是万能的隐私工具，以下场景请谨慎使用或选择更专业的方案：

- **高风险通信**（记者、活动人士、举报人等面临国家级对手的场景）——流量混淆有限、TOFU 有弱点、无离线收件箱，不适合对抗认真的流量分析
- **需要长期留存重要记录**——阅后即焚会主动销毁消息；本地存储加密后若忘记锁屏密码，数据**永久无法恢复**
- **多设备实时同步**——当前无实时多设备同步，消息只存在当前浏览器。可用备份导出/导入在设备间迁移（需同一锁屏密码）
- **公共或共享设备**——本地数据存在浏览器 profile 里，他人用同一浏览器可访问（除非设置了锁屏密码）

---

## ✦ 界面与体验（v1.8.0 移动端大厂化改造）

Nymir 在 **v1.8.0** 完成了一轮**移动端体验的大厂化改造（M1–M7）**，让产品在手机上更接近主流 IM 的体感：

- **底部 Tab 导航**：常驻 `BottomTabBar`，主分区「对话 / 设置」，降低学习成本，操作更顺手
- **统一二级页面容器**：备份、信令、关于、身份核对等二级面统一用 `BottomSheet` 半屏抽屉承载，支持下划关闭、保持对话上下文，告别全屏跳转打断
- **图标体系升级**：引入 `lucide-react` 替换散落的 emoji 图标，矢量清晰、可主题着色、跨平台一致
- **玻璃拟态收敛**：降低模糊半径，在质感与正文可读性之间回退一步，长时间阅读不刺眼
- **首次引导页（Welcome）**：仅首次（未设置锁屏密码）展示，用三张卡片讲清「无后端 / 端到端加密 / 阅后即焚」核心卖点，再进入密码设置
- **身份核对前置（M7）**：设置页新增「身份与安全码」入口，可在**建连前**分享身份串 / 二维码、或粘贴对方串即时算出安全码——无需对方在线、无需加入房间，先把中间人防住（详见 [ADR-0010](./docs/adr/0010-mobile-ui-redesign.md)）

> 改造只动了前端 UI 与少量依赖，**不触碰加密 / 协议层**，安全模型与之前版本完全一致。

---

## ✦ 路线图

### 已完成 ✅

- [x] P2P 实时通信、阅后即焚、本地存储与加密备份
- [x] E2EE、密文签名、每消息 HKDF、验签失败 UI 提示
- [x] 持久化身份密钥（刷新不变，TOFU 长期有效）+ v4 per-install 随机盐
- [x] 跨设备备份恢复（V3 备份文件自带盐）
- [x] localStorage 敏感键删除（仅 `removeItem`，无覆写；浏览器不保证物理擦除）
- [x] 可验证密钥轮换协议（签名衔接，显式 API，ADR-007）
- [x] 密钥轮换 UI 入口（手动轮换 + 确认交互 + 结果反馈，v1.3.0）
- [x] 自动密钥轮换策略（每 100 条消息触发，对端在线时轮换，v1.4.0）
- [x] CI 测试门禁（typecheck + lint + test + 三端 E2E）
- [x] 流量随机化（噪声间隔/长度 + ping 间隔，打破固定特征）
- [x] 弱前向保密（一次性临时 X25519 密钥，断连丢弃，ADR-008）
- [x] 信令节点可自配 / 自托管（三策略 URL + 冗余数可在设置中修改，ADR-009）
- [x] 建连前离线身份核对（导出/粘贴身份串算安全码，ADR-009）
- [x] 移动端大厂化改造 M1–M7（底部 Tab 导航 / BottomSheet 二级页 / lucide 图标 / 玻璃拟态收敛 / 首次引导 / 身份核对前置，v1.8.0）
- [x] 关于页「开源致谢」（设置 → 关于 抽屉内可折叠列出 9 个运行时依赖及许可证，中英双语，与 README 致谢一致，v1.9.0）

### 计划中 🚀

- [ ] 消息搜索、语音、多设备同步
- [ ] 加密 rendezvous（需 fork Trystero 改造 Nostr 协调协议）
- [ ] 带外核对结果持久化为「已验证」（需重设计 TOFU/轮换状态机）

---

## ✦ 快速开始

```bash
git clone https://github.com/xiaoyu-hue/Nymir.git
cd Nymir && npm install && npm run dev
```

---

## ✦ 开源协议

本项目采用**分离式许可证**：

| 部分 | 许可证 | 说明 |
|------|--------|------|
| **代码**（`src/`、`index.html`、配置文件、测试等） | [AGPL-3.0](./LICENSE) | 自由使用、修改与分发，需保持开源 |
| **文档**（`docs/`、README.md、CHANGELOG.md、SECURITY.md 等） | [CC BY-NC-SA 4.0](./LICENSE-DOCS) | 可自由分享与演绎，禁止商用，需署名且相同方式共享 |

> **为什么分开？** 代码采用 AGPL-3.0 确保软件本身保持开源；文档采用 CC BY-NC-SA 4.0 保护原创内容的著作权，防止被商用。这与[时念 ShiNian](https://github.com/xiaoyu-hue/shinian) 的许可证结构一致。

**第三方组件**：Nymir 所使用的第三方开源组件均**保留其原有的开源许可证与版权声明**，不因本项目的授权方式而改变。完整的组件清单、许可证类型与版权信息见 [THIRD-PARTY-LICENSES.md](./THIRD-PARTY-LICENSES.md)（涵盖全部运行时与开发依赖）。

## ✦ 致谢与依赖

Nymir 站在这些开源项目的肩膀上。没有它们，一个零编程基础的作者不可能做出这个项目。

### 运行时依赖

| 项目 | 协议 | 说明 |
|------|------|------|
| [React](https://react.dev) | MIT | UI 框架 |
| [React DOM](https://react.dev) | MIT | DOM 渲染 |
| [lucide-react](https://lucide.dev) | ISC | 矢量图标（替代 emoji，可主题着色） |
| [@trystero-p2p/mqtt](https://www.npmjs.com/package/@trystero-p2p/mqtt) | MIT | P2P 信令（MQTT 通道） |
| [@trystero-p2p/torrent](https://www.npmjs.com/package/@trystero-p2p/torrent) | MIT | P2P 信令（WebTorrent 通道） |
| [@trystero-p2p/nostr](https://www.npmjs.com/package/@trystero-p2p/nostr) | MIT | P2P 信令（Nostr 通道，降级策略） |
| [idb](https://github.com/jakearchibald/idb) | ISC | IndexedDB 封装 |
| [qrcode](https://www.npmjs.com/package/qrcode) | MIT | QR 码生成（SVG 输出） |
| [jsqr](https://github.com/cozmo/jsQR) | Apache-2.0 | QR 码摄像头扫描 |

### 开发与工具链

| 项目 | 协议 | 说明 |
|------|------|------|
| [TypeScript](https://www.typescriptlang.org) | Apache-2.0 | 类型系统 |
| [Vite](https://vite.dev) | MIT | 构建工具 |
| [Vitest](https://vitest.dev) | MIT | 测试框架（319 个测试） |
| [Oxlint](https://oxc.rs) | MIT | 代码检查（CI 门禁） |
| [vite-plugin-pwa](https://vite-pwa-org.netlify.app) | MIT | PWA 支持（可安装、离线可用） |
| [jsdom](https://github.com/jsdom/jsdom) | MIT | DOM 测试环境 |
| [@testing-library/react](https://testing-library.com) | MIT | React 组件测试 |
| [husky](https://typicode.github.io/husky/) | MIT | Git hooks 管理（pre-commit 门禁） |
| [@types/qrcode](https://www.npmjs.com/package/@types/qrcode) | MIT | QR 码类型声明|

### 安全扫描与审计（CI 门禁）

| 项目 | 协议 | 说明 |
|------|------|------|
| [GitHub CodeQL](https://codeql.github.com) | — | 代码安全分析（必检门禁） |
| [Semgrep](https://semgrep.dev) | LGPL-2.1 | 静态应用安全测试，SAST 规则（必检门禁） |
| [OSV-Scanner](https://google.github.io/osv-scanner/) | Apache-2.0 | 依赖漏洞聚合扫描（OSV 数据库） |
| [Socket Security](https://socket.dev) | — | 供应链依赖安全扫描（GitHub App） |
| [Dependabot](https://github.com/dependabot) | — | 依赖漏洞告警与自动安全修复 |

### 特别致谢

- **WebCrypto API**（W3C 标准，浏览器内置）—— X25519 密钥协商、AES-256-GCM 加解密、HKDF 密钥派生、Ed25519 签名全部基于此。Nymir 不实现任何密码学原语，只调用浏览器经过审计的内置实现。
- **所有为开源社区贡献代码、文档和时间的人。**

### 安全码设计灵感

"安全码核对"这一功能并非凭空设计，而是借鉴了主流端到端加密通讯工具的成熟思路：

- **Signal 的 Safety Number / WhatsApp 的 Security Code**——把双方身份公钥派生为人类可比对的短码，再通过带外渠道核对。这一基本思路被直接沿用。
- **Matrix / Element 的 SAS（Short Authentication String）**——"15 位十进制数字分 3 组显示"的形式，参考自 Matrix 的 decimal 验证方式。
- **Telegram 通话的 emoji 密钥、Matrix 的 7-emoji 验证**——为 emoji 视觉辅助提供了灵感。

我们也吸收了它们的教训：Matrix 社区已在 [MSC4405](https://github.com/matrix-org/matrix-spec-proposals/pull/4405) 中提议弃用 emoji 验证（不同操作系统渲染不一致），因此 Nymir 把 **15 位数字作为唯一主验证手段**，emoji 仅作扫一眼的视觉辅助。我们未直接复用上述项目的代码或 emoji 表，派生公式与 64 个 emoji 均为独立实现。

## ✦ 贡献

请阅读 [贡献者行为准则](./CODE_OF_CONDUCT.md)。协作约束见 [AGENTS.md](./AGENTS.md)。

关于作者，见 [AUTHOR.md](./docs/AUTHOR.md)；全部项目文档见 [docs/](./docs/README.md)。

---

*Nymir — 让秘密只属于你*

