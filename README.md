<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/brand/rbq-lockup-bilingual-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/brand/rbq-lockup-bilingual-light.svg" />
  <img alt="RBQ · 绒布球 (Fluff Lab)" src="./assets/brand/rbq-lockup-bilingual-light.svg" height="68" />
</picture>

<br />

### 把想法画下来，也让剧情长出画面与声音

面向 **SillyTavern（酒馆）** 的 NovelAI 插画、AI 自动分镜、正文漫画、五维实景语音与自由创作工作室扩展。<br />
全面对齐 NovelAI V4.5 / V5 协议，原生提供品牌深浅色域与跟随酒馆自适应双体验。

<p>
  <strong>v1.6.2</strong> ·
  <a href="#v16-近期更新亮点">更新亮点</a> ·
  <a href="#核心功能">核心功能</a> ·
  <a href="#安装迁移与更新">安装与迁移</a> ·
  <a href="#交流与反馈">QQ 交流群：975575164</a> ·
  <a href="./SPONSORS.md">赞助支持</a> ·
  <a href="#免责声明">免责声明</a> ·
  <a href="https://github.com/TTWParty/rongbuqiu/releases">版本发布</a>
</p>

<img src="./assets/brand/banner-rongbuqiu.png" alt="RBQ · 绒布球 SillyTavern 扩展封面" width="100%" />

</div>

---

## 界面一览

遵循 **RBQ · 绒布球（Fluff Lab）** 品牌设计语言构建的桌面工作室、内嵌状态条、内置更新公告与移动端陪伴态悬浮球。下方预览会自动跟随你当前的 GitHub 深浅主题切换：

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/brand/ui-showcase-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/brand/ui-showcase-light.png" />
    <img src="./assets/brand/ui-showcase-light.png" alt="RBQ · 绒布球桌面工作室与内置更新公告界面预览" width="100%" />
  </picture>
  <sub>左：桌面工作室与聊天页底部状态条（支持跟随酒馆 / 品牌深色 / 品牌浅色） · 右：v1.5.0 内置更新公告面板与灵动陪伴态悬浮球</sub>
</div>

---

## v1.6 近期更新亮点

> [!TIP]
> **内置「更新公告」正式上线**：以后发现新版本时，可直接在更新横幅点击 **「更新了什么」** 预先查看改动；升级完成后首次打开面板也会弹出温和提示。平时可在 **设置 › 通用 › 版本与更新**、底部版本号或桌面命令面板（`Ctrl+Shift+K`）随时查阅完整日志（[changelog.json](./changelog.json)）。

- **0 点极速样音试听、个人专属音色同步与点播自动连播（v1.6.1 – v1.6.2）**：设置页与角色工坊音色试听切换为 0 点自带样音直播（服务端共享缓存 + 本机秒开复用，免等待不扣点）；在 RBQ 网页控制台「AI 语音 › 音色库与添加」自助搜索并添加的专属音色会自动同步到插件并以 `[我的]` 置顶供任意角色绑定；修复「点播时合成」模式下开启顺序自动连播无法自动接续合成下一条的问题。
- **五维 AI 实景语音分镜与图声独立直触（v1.6.0）**：按剧情对白与中文潜台词自动匹配 77 套环境/动作拟音池、物理空间混响与传声介质，在对应角色台词段落下方挂载原位语音胶囊条（原生穿透同源前端卡 `iframe` 并适配浅色信纸）；每条楼层提供独立出图 / 配音按钮，桌面状态条、右键菜单与移动端快捷面板均可一键单出图或单配音（结果按域无损合并、互不覆盖），设置中可按需选择「自动出图 + 配音 / 仅自动出图 / 仅自动配音」；内置「标准实景 / 影院精演」双档声音引擎、原生双人同室对手戏、角色工坊专属音色绑定与试听、前置/尾部引导防软化无损升级，以及本机 IndexedDB 零点秒播缓存。
- **前端卡 `iframe` 穿透与 TT 酒馆深度适配（v1.5.1 – v1.5.3）**：懒加载同源 `iframe` 桥接，自动跳过 **酒馆助手（`.TH-render`）/ 小白X（`.xiaobaix-iframe-wrapper`）** 的隐藏 `<pre>` 源码块并穿透至 `iframe` 内（含多层嵌套 iframe）精准插图、隐藏原始生图标签与浅色信纸高对比自适配；支持跨节点/换行/弯引号标签清理、`white-space: pre-wrap` 纯换行分段、TT 酒馆异步提交与虚拟滚动重挂，并对真隔离沙盒 `iframe` 提供底部剧情摘要降级提示。

- **RBQ · 绒布球品牌视觉焕新**：落地 **Fluff Lab** 官方视觉体系（深林墨绿 `#0D1B17`、瓷薄荷白 `#F3F6F4`、活力柿橙 `#FF5A36`、奶油柠黄 `#FFD23F`），外观支持 **`跟随酒馆 | 品牌深色 | 品牌浅色`** 三档切换，兼顾官方品牌质感与酒馆自定义主题融合。
- **全入口双形态官方标志**：悬浮球、手机快捷面板与聊天状态条采用「灵动陪伴态」，桌面工作室、控制台、新手向导与酒馆菜单采用「正式盘绒 Q」，同步修复向导浅色顶栏图标对比度问题。
- **根治聊天页滑动顿挫卡顿**：重构 4 层确定性样式加载管线，将主题令牌提升至 `:root` 单次计算，消除触屏滑动整页 DOM 扫描与 `<html>` 样式抖动，移除悬浮球离屏滤镜，并启用原生 `overflow-anchor` 锚定与卡片布局隔离。
- **智能导演与自动比例构图**：新增「智能自由视角」官方默认分镜规则、AI 自动比例构图（按场景自动匹配竖图 / 横图 / 方图，并支持单卡切比例重画）、标签模式世界书比例标记协议与可视化视觉模板直选。
- **分镜 AI 与角色参考世界书增强**：开放原生思维链档位（关闭 / 低 / 中 / 高）、可配置前情上下文层数、多模态 Canvas 文本转图、Unicode 编码转写，以及「角色参考世界书」按条目精细勾选。

---

## 核心功能

### 三种剧情出图引擎

| 模式 | 触发与工作方式 | 核心能力 |
| :--- | :--- | :--- |
| **标签触发** | 监听聊天回复中的图像标签自动生成插画卡片 | 自定义起止标记与正则、世界书比例标记协议、一键复制生成指令 |
| **AI 自动分镜** | 由分镜 LLM 阅读当前楼层剧情并自动拆分多机位画面 | 智能自由视角（默认推荐）与第一/第三人称规则、自动判断横竖方图比例、思维链档位、多模态转图与编码转写 |
| **AI 正文漫画** | 将当前剧情改编为多页日漫或竖版条漫 | AI 自由切格与经典几何版式、NovelAI V5 原生绘字、前端矢量气泡拖动微调与纯画面模式 |

### 角色工坊 3.0 与自由创作工作台

- **全协议接入与流式显影**：支持 RBQ 中转接口、NovelAI 官方账号（直连 `image.novelai.net`）及自定义中转地址；完整对齐 NovelAI V5 官方 `multipart/form-data` 协议与流式显影进度，内置卡流保护与无感代理回退。
- **角色工坊 3.0 与 V5 零消耗锁脸**：独立「角色」资产区（角色列表 / 服装库 / 角色工坊），支持从世界书、角色卡与本地文件批量提取角色；支持「角色参考世界书」实时挂载与条目精筛、8 档分槽定妆试画（白/蓝/灰证件照、黄金构图种子池、三视图与横版设定表）、看图提纯与文字提纯锁脸、角色级防漂移负面词（`charUc`）、NovelAI 官方 `Other (1other)` 性别档位及衣柜换装记忆。
- **自由创作工作台（插画 / 漫画制片）**：独立于当前聊天的双创作专区（`Ctrl+Shift+B` / 工作室 / 快捷面板一键直达），内置云端 10 万双语 Tag 词库按需加载与视觉模板直选、V5 Medium 自动精简无效负面栏、2D 多角色站位坐标、导入图片解析（NAI 原图无损扒词 + 普通图反推/换人）、官网级局部重绘（1/8 隐空间 Inpaint 蒙版、局部高清放大与无损融回）/ 垫图 / 扩图 / AB 对比、空白分格建页，以及长条漫 PNG / `.zip` / `.cbz` 导出。
- **完整备份与多标签自愈**：支持导出与恢复全量 JSON 备份，支持一键导入旧版 `SillyTavern-RBQ-Draw` 的设置、角色与图片历史，并具备单设备多标签页角色库自愈能力。

### 桌面端与移动端双端设计

| 终端环境 | 专属交互体验 |
| :--- | :--- |
| **桌面端**（宽屏精确指针） | 聊天框内嵌大图卡片与底部状态条 · 全屏工作室（Studio）· 右侧滑入检查器 · 钉住对比窗 · 命令面板 `Ctrl+Shift+K` · 看图器滚轮缩放与快捷键 |
| **移动端**（手机 / 平板触屏） | 自动挂边悬浮球（**绒布球 / 摸鱼猫咪 / 发呆小孩 / 极简微光**）· 快捷面板一键切模式 · 工作台与角色工坊双视图切换 · 原生滑动翻页与单层画风抽屉 |

---

## RBQ · 绒布球品牌设计语言

本扩展遵循 **RBQ · 绒布球（Fluff Lab）v1.0** 跨站设计规范，采用双形态品牌标志，并在默认保留「跟随酒馆」自适应能力的同时，提供高对比度官方品牌色域：

<table>
  <tr>
    <td align="center" width="110">
      <img src="./assets/brand/rbq-mark-formal.svg" width="52" height="52" alt="正式盘绒 Q" />
    </td>
    <td>
      <strong>正式盘绒 Q（Formal Mark）</strong><br />
      六圆弧不对称绒球轮廓配合 <code>evenodd</code> 镂空字母 Q，用于桌面工作室顶栏、控制台、新手向导与酒馆扩展菜单。
    </td>
    <td align="center" width="110">
      <img src="./assets/brand/rbq-mark-companion.svg" width="52" height="52" alt="灵动陪伴态" />
    </td>
    <td>
      <strong>灵动陪伴态（Tavern Companion）</strong><br />
      活力柿橙绒球搭配深林墨绿弯眼与奶油柠黄腮红，用于默认悬浮球、移动端快捷面板与聊天底部状态条入口。
    </td>
  </tr>
</table>

| 外观模式 | 适用场景 | 色彩方案 |
| :--- | :--- | :--- |
| **跟随酒馆**（默认） | 贴合你的自定义 SillyTavern 主题 | 自动读取酒馆 `--SmartThemeBlurTintColor` / `--SmartThemeBodyColor` 派生中性面（内置 WCAG AA 对比度守护）并融合柿橙强调色 |
| **品牌深色** | 深林暗房工作室视觉 | 深林墨绿 `#0D1B17` / `#142722` · 瓷薄荷白 `#F3F6F4` · 活力柿橙 `#FF5A36` · 奶油柠黄 `#FFD23F` |
| **品牌浅色** | 明亮画纸清爽阅读感 | 瓷薄荷白 `#F3F6F4` / `#FFFFFF` · 深林墨绿 `#0D1B17` · 柿橙深文 `#D94120`（对比度 AA ≥ 4.5:1） |

---

## 安装、迁移与更新

### 方式一：通过 SillyTavern 扩展管理安装（推荐）

1. 打开 SillyTavern，进入 **扩展（Extensions）** → **安装扩展（Install Extension）**。
2. 粘贴下方公开仓库地址并确认安装：
   ```text
   https://github.com/TTWParty/rongbuqiu
   ```
3. 安装完成后刷新页面，跟随自动弹出的 3 步新手设置向导即可完成画图 Key 检测、线路选择与出图模式配置。

### 方式二：手动下载发布包安装

1. 前往 [GitHub Releases](https://github.com/TTWParty/rongbuqiu/releases/latest) 下载最新 `rongbuqiu-1.6.2.zip`。
2. 解压到 SillyTavern 的 `data/<你的用户名>/extensions/` 目录，确保目录层级如下：
   ```text
   extensions/rongbuqiu/
   ├── manifest.json
   ├── changelog.json
   ├── assets/
   └── dist/
       ├── boot.js
       ├── boot.css
       └── ...
   ```
3. 刷新 SillyTavern 页面生效。

### 从旧版 `SillyTavern-RBQ-Draw` 迁移

如果你此前使用旧版 [SillyTavern-RBQ-Draw](https://github.com/TTWParty/SillyTavern-RBQ-Draw)，无需手动重建配置：

1. 安装新版 **绒布球生图（rongbuqiu）** 后，建议先在酒馆扩展管理中禁用旧版 `SillyTavern-RBQ-Draw`，避免两套扩展重复触发出图。
2. 打开绒布球 **设置 › 备份与导入**，点击 **「从旧版 RBQ 导入」**，即可一键迁移旧版设置、角色库与图片历史记录。

### 查看更新与版本升级

- **常规 SillyTavern**：打开控制台或桌面工作室会自动静默检查新版本；发现更新时点击横幅上的 **「更新了什么」** 即可先看日志再点 **「立即更新」**。
- **TT 酒馆 / 托管环境**：请直接在酒馆内置的扩展管理页中执行更新；更新后打开绒布球仍可自动弹出本次更新公告摘要。

---

## 常见问题

<details>
<summary><strong>1. 如何切换「跟随酒馆」或 RBQ 官方「品牌深色 / 品牌浅色」？</strong></summary>

打开 **设置 › 通用与外观 › 外观主题**，或按 `Ctrl+Shift+K` 打开桌面命令面板直接搜索「外观主题」，即可在 **跟随酒馆 / 品牌深色 / 品牌浅色** 之间即时切换，无需刷新页面。

</details>

<details>
<summary><strong>2. 之前滑动聊天记录有点卡顿，升级后还需要额外设置吗？</strong></summary>

无需额外设置。v1.5.0（含 v1.4.19 性能修复）已默认将主题令牌提升至全局单次计算、移除悬浮球离屏滤镜并启用原生滚动锚定与卡片布局隔离，升级刷新后即刻生效。

</details>

<details>
<summary><strong>3. 每次更新后想确认到底改了什么，在哪里查看？</strong></summary>

可在任意时刻通过以下入口打开内置 **「更新公告」** 面板：
1. 新版本提醒横幅上的 **「更新了什么」** 按钮；
2. 升级后顶部提示条的 **「查看更新公告」**；
3. **设置 › 通用与外观 › 版本与更新 › 更新公告**，或直接点击面板底部版本号。

</details>

<details>
<summary><strong>4. 角色与聊天画图记录存在哪里？换设备怎么迁移？</strong></summary>

所有配置、角色卡、服装库与生图历史均保存在你本地的酒馆环境与浏览器存储中。更换设备或重装酒馆前，请在 **设置 › 备份与导入** 中导出完整 JSON 备份，并在新环境中一键恢复。

</details>

---

## 交流与反馈

欢迎加入社区交流绘图经验、画师串预设、角色工坊用法与使用反馈：

- **QQ 交流群**：Novel ai 绘图交流群，群号 **`975575164`**
- **问题反馈与建议**：请在 [GitHub Issues](https://github.com/TTWParty/rongbuqiu/issues) 提交，建议附上**版本号**（设置底部可见）、**使用终端（桌面 / 手机）**、**复现步骤**与相关报错截图，方便快速定位。

---

## 赞助支持

感谢每一位陪伴和支持绒布球持续打磨与更新的朋友。完整赞助说明与致谢名单请参阅 [SPONSORS.md](./SPONSORS.md)。

<div align="center">
  <table>
    <tr>
      <td align="center" width="140">
        <img src="./assets/sponsors/sora.jpg" width="60" height="60" alt="Sora" style="border-radius: 50%;" /><br />
        <sub><b>Sora</b></sub>
      </td>
      <td align="center" width="140">
        <img src="./assets/sponsors/dantachaopingceng.jpg" width="60" height="60" alt="蛋挞超平层" style="border-radius: 50%;" /><br />
        <sub><b>蛋挞超平层</b></sub>
      </td>
    </tr>
  </table>
  <sub>赞助渠道即将开放，敬请期待 · <a href="./SPONSORS.md">查看赞助说明与完整致谢名单</a></sub>
</div>

---

## 免责声明

在使用本扩展前，请仔细阅读并理解以下条款：

1. **第三方服务与内容合规**：本扩展仅作为 SillyTavern 前端生图与工作流辅助工具，不内置也不托管任何图像或语言生成模型。使用者调用 NovelAI 官方接口、第三方中转服务或大语言模型（LLM）所产生的一切请求、提示词及生成内容，均由使用者自行负责，须严格遵守所在地法律法规及对应服务商的使用条款，严禁用于任何违法违规、侵犯他人知识产权、肖像权或其他合法权益的用途。
2. **账号凭证与本地隐私**：用户的 API Key、账号令牌、提示词预设、角色设定与图片历史均仅存储于本地浏览器及 SillyTavern 实例中；本扩展不会向作者或无关第三方服务器收集、上传或记录你的私有密钥与聊天内容（主动触发的画图请求、AI 分镜请求及 GitHub / jsDelivr 版本检测与云端词库拉取除外）。请妥善保管本地配置与导出的备份文件。
3. **独立性与无隶属声明**：本项目为独立社区维护的扩展工具，与 SillyTavern 官方团队、NovelAI（Anlatan）及任何第三方模型/中转服务提供方均不存在官方隶属、代理或担保关系；文中提及的商标与产品名称归其各自所有者享有。
4. **按现状提供与风险提示**：本扩展按「现状（AS-IS）」免费提供，不对第三方接口的可用性、限流策略、价格或 Anlas 消耗变动、模型输出效果以及因浏览器缓存清理、酒馆更新或误操作导致的本地数据损失提供明示或默示担保。建议对重要角色库与配置定期执行 **备份与导入 › 导出完整备份**。

---

## 生态与许可

- **RBQ 官网入口**：[rbq.my](https://rbq.my)
- **NovelAI 中转服务**：[gnai.rbq.my](https://gnai.rbq.my)
- **画师串与提示词工坊**：[market.rbq.my](https://market.rbq.my)
- **版本发布记录**：[github.com/TTWParty/rongbuqiu/releases](https://github.com/TTWParty/rongbuqiu/releases)
- **许可证说明**：本项目暂未声明开源许可证。
