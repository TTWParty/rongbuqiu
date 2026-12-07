<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/brand/rbq-lockup-bilingual-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/brand/rbq-lockup-bilingual-light.svg" />
  <img alt="RBQ · 绒布球 (Fluff Lab)" src="./assets/brand/rbq-lockup-bilingual-light.svg" height="72" />
</picture>

### 把想法画下来，也让剧情长出画面

面向 **SillyTavern（酒馆）** 的 NovelAI 插画、AI 分镜与正文漫画扩展 · 全端适配桌面与移动端

<p>
  <a href="https://github.com/TTWParty/rongbuqiu/releases/latest">
    <img alt="Release v1.5.0" src="https://img.shields.io/badge/release-v1.5.0-FF5A36?style=flat-square&labelColor=0D1B17" />
  </a>
  <img alt="SillyTavern Extension" src="https://img.shields.io/badge/SillyTavern-Extension-142722?style=flat-square&labelColor=0D1B17" />
  <img alt="NovelAI V4.5 / V5" src="https://img.shields.io/badge/NovelAI-V4.5%20%2F%20V5-FF5A36?style=flat-square&labelColor=0D1B17" />
  <img alt="Desktop & Mobile" src="https://img.shields.io/badge/UI-Desktop%20%26%20Mobile-22C55E?style=flat-square&labelColor=0D1B17" />
</p>

<p>
  <a href="#-v150-里程碑亮点">v1.5.0 亮点</a> ·
  <a href="#-核心能力一览">核心能力</a> ·
  <a href="#-rbq--绒布球品牌设计语言">品牌设计语言</a> ·
  <a href="#-安装方法">安装方法</a> ·
  <a href="#-快捷上手">快捷上手</a> ·
  <a href="https://github.com/TTWParty/rongbuqiu/releases">版本发布页</a>
</p>

<img src="./assets/brand/banner-github.png" alt="RBQ · 绒布球开源生态封面" width="100%" />

</div>

---

## ✨ v1.5.0 里程碑亮点

> [!TIP]
> **内置「更新公告」已上线**：以后每次发现新版本，可直接点横幅上的 **「更新了什么」** 预览远端更新内容；升级后首次打开面板也会温和提示本次变动，平时可在 **设置 › 通用 › 版本与更新**、底部版本号或桌面命令面板（`Ctrl+Shift+K`）随时查阅全部历史日志（[changelog.json](./changelog.json)）。

- **RBQ · 绒布球品牌视觉焕新**：落地 **Fluff Lab** 官方色域（深林墨绿 `#0D1B17` / 瓷薄荷白 `#F3F6F4` / 活力柿橙 `#FF5A36` / 奶油柠黄 `#FFD23F`），外观支持 **`跟随酒馆 | 品牌深色 | 品牌浅色`** 三档切换，兼顾品牌质感与酒馆主题自适应。
- **全入口双形态官方标志**：悬浮球、快捷面板与聊天状态条采用「灵动陪伴态」，桌面工作室、控制台、设置向导与酒馆菜单采用「正式盘绒 Q」，同步修复向导浅色顶栏图标不可见问题。
- **界面滑动顿挫根治与 UI 重构**：4 层确定性样式加载管线、移动端工作台与角色工坊双视图切换；主题令牌提升至 `:root` 单次计算、消除触屏滑动整页扫描与 `<html>` 样式抖动、移除固定悬浮球离屏滤镜并启用原生 `overflow-anchor` 与布局隔离。
- **智能导演与自动比例**：新增「智能自由视角」官方默认规则、自动比例构图判断（自动选竖图 / 横图 / 方图 + 单卡切比例重画）、标签模式世界书比例标记协议与可视化视觉模板直选。
- **分镜 AI 与世界书增强**：开放原生思维链档位控制（关闭 / 低 / 中 / 高）、可配置前情上下文层数、多模态 Canvas 文本转图、Unicode 编码转写及「角色参考世界书」按条目精细勾选。

---

## 🚀 核心能力一览

### 三种出图方式

| 模式 | 工作方式 | 核心亮点 |
| :--- | :--- | :--- |
| **标签触发** | 监听回复中的图像标签生成插画卡片 | 支持自定义开始/结束标记与正则、世界书比例标记协议与一键复制指令 |
| **AI 自动分镜** | LLM 阅读剧情并自动拆分多机位分镜 | 内置智能自由视角（默认推荐）及第一/第三人称官方规则、自动比例、思维链档位、多模态转图与编码转写 |
| **AI 正文漫画** | 将当前楼层剧情改编为多页日漫 / 条漫 | 支持 AI 自由切格与经典几何版式、V5 原生绘字、前端高清矢量台词气泡拖动微调与纯画面模式 |

### 角色工坊 3.0 与自由创作工作台

- **多种接入与官方 V5 协议对齐**：支持 RBQ 中转接口、NovelAI 官方账号（直连 `image.novelai.net`）及自定义中转地址，全面采用 NovelAI V5 官方 `multipart/form-data` 格式与流式显影进度（带卡流保护与无感代理回退）。
- **角色工坊 3.0 & V5 零消耗锁脸**：独立「角色」主资产区（角色列表 / 服装库 / 角色工坊），支持世界书 / 角色卡 / 本地文件多角色批量提取、「角色参考世界书」实时挂载与按条目精筛、8 档分槽定妆试画（白/蓝/灰标准证件照、黄金构图种子池、三视图与横版设定表）、看图提纯与文字提纯锁脸、角色级防漂移负面词 (`charUc`)、NovelAI 官方 `Other (1other)` 性别档位及锁定衣柜换装记忆。
- **自由创作工作台（插画 / 漫画制片）**：100% 独立于当前聊天的两大创作专区（`Ctrl+Shift+B` / 工作室 / 快捷面板一键直达），内置云端 10 万双语 Tag 词库按需加载与可视化视觉模板直选、V5 Medium 自动隐藏无效负面栏、2D 多角色站位坐标、导入图片解析生成（NAI 原图无损扒词 + 普通图视觉反推/换人）、官网级局部重绘（Inpaint 1/8 隐空间蒙版、局部高清放大与无损融回原图）/ 垫图 / 扩图 / AB 对比、零 LLM 空白分格建页，以及长条漫 PNG / `.zip` / `.cbz` 电子书导出。
- **全量备份与自愈同步**：支持一键从旧版 RBQ 导入配置、角色与图片历史，支持导出 / 恢复完整 JSON 备份，并具备单设备多标签角色库自愈能力。

### 桌面端 & 移动端专属体验

| 端侧 | 专属交互设计 |
| :--- | :--- |
| **桌面端**（`>= 901px` 精确指针） | 聊天框内嵌大图卡片与底部状态条 · 全屏工作室（Studio）· 右侧滑入检查器 · 钉住对比窗 · 命令面板 `Ctrl+Shift+K` · 看图器滚轮缩放与快捷键 |
| **移动端**（手机 / 平板触屏） | 自动挂边悬浮球（**绒布球 / 摸鱼猫咪 / 发呆小孩 / 极简微光**）· 快捷面板一键切模式 · 工作台与角色工坊双视图切换 · 原生滑动翻页与单层画风抽屉 |

---

## 🎨 RBQ · 绒布球品牌设计语言

本扩展遵循 **RBQ · 绒布球（Fluff Lab）v1.0** 跨站视觉规范，采用双形态标志与 `52% · 26% · 15% · 7%` 创作工作室色域，并完整保留「跟随酒馆」动态适配层：

<table>
  <tr>
    <td align="center" width="120">
      <img src="./assets/brand/rbq-mark-formal.svg" width="56" height="56" alt="正式盘绒 Q" />
    </td>
    <td>
      <strong>正式盘绒 Q（Formal Mark）</strong><br />
      六圆弧不对称绒球轮廓 + 纯 <code>evenodd</code> 真透明镂空 Q；用于桌面工作室顶栏、控制台、设置向导与酒馆扩展菜单。
    </td>
    <td align="center" width="120">
      <img src="./assets/brand/rbq-mark-companion.svg" width="56" height="56" alt="灵动陪伴态" />
    </td>
    <td>
      <strong>灵动陪伴态（Tavern Companion）</strong><br />
      柿橙绒球 + 深林墨绿弯眼 + 奶油柠黄腮红；用于默认悬浮球、手机快捷面板与聊天状态条品牌入口。
    </td>
  </tr>
</table>

| 主题模式 | 适用场景 | 核心色值 |
| :--- | :--- | :--- |
| **跟随酒馆**（默认） | 融入你的自定义 SillyTavern 主题 | 自动从 `--SmartThemeBlurTintColor` / `--SmartThemeBodyColor` 派生中性面（含 WCAG AA 对比度守护）+ 活力柿橙强调色 |
| **品牌深色** | 深林暗房工作室质感 | 深林墨绿 `#0D1B17` / `#142722` · 瓷薄荷白 `#F3F6F4` · 活力柿橙 `#FF5A36` · 奶油柠黄 `#FFD23F` |
| **品牌浅色** | 明亮画纸清爽阅读感 | 瓷薄荷白 `#F3F6F4` / `#FFFFFF` · 深林墨绿 `#0D1B17` · 柿橙深文 `#D94120`（AA ≥ 4.5:1） |

---

## 📦 安装方法

### 方式一：通过 SillyTavern 扩展管理安装（推荐）

1. 打开 SillyTavern → **扩展（Extensions）** → **安装扩展（Install Extension）**。
2. 粘贴公开仓库地址并确认安装：
   ```text
   https://github.com/TTWParty/rongbuqiu
   ```
3. 安装完成后刷新页面，按自动弹出的 3 步新手设置向导完成配置即可。

### 方式二：手动下载发布包安装

1. 前往 [GitHub Releases](https://github.com/TTWParty/rongbuqiu/releases/latest) 下载 `rongbuqiu-1.5.0.zip`。
2. 解压至 SillyTavern 的 `data/<你的用户名>/extensions/` 目录，确认目录结构如下：
   ```text
   extensions/rongbuqiu/
   ├── manifest.json
   ├── changelog.json
   ├── assets/brand/
   └── dist/
       ├── boot.js
       ├── boot.css
       └── ...
   ```
3. 刷新 SillyTavern 即可生效。

---

## 💡 快捷上手

1. **首次配置**：页面就绪后自动弹出 3 步新手向导（也可在控制台 / 工作室 › **重新看引导** 重开），一站式完成画图 Key 检测、线路切换、出图方式与分镜 AI 测试。
2. **外观切换**：在 **设置 › 通用 › 外观主题** 或桌面命令面板（`Ctrl+Shift+K`）随时切换 **跟随酒馆 / 品牌深色 / 品牌浅色**。
3. **切换出图方式**：在悬浮球快捷面板、桌面状态条或设置顶部随时切换 **标签 / AI 分镜 / 漫画**。
4. **查看更新公告与升级**：打开控制台或桌面工作室会自动静默检查更新，点击横幅上的 **更新了什么** 或 **设置 › 通用 › 版本与更新 › 更新公告** 即可预览变动并一键升级（TT 酒馆请在内置扩展管理中更新）。
5. **数据备份**：重要聊天与角色库建议定期在 **设置 › 备份与导入** 中导出完整 JSON 备份。

---

## 🌐 RBQ · 绒布球生态

- 官网入口：[rbq.my](https://rbq.my)
- NovelAI 中转服务：[gnai.rbq.my](https://gnai.rbq.my)
- 画师串与提示词工坊：[market.rbq.my](https://market.rbq.my)
- 问题反馈与版本发布：[github.com/TTWParty/rongbuqiu/releases](https://github.com/TTWParty/rongbuqiu/releases)
