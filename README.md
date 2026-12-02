# fengshui-skill

> 面向**实景视频、现场照片与户型图勘测**的风水实战 Agent Skill（采用 `SKILL.md` 渐进式披露规范，支持多流派与多师源知识持续扩展）
>
> A practical Chinese Feng Shui assessment & site-selection Agent Skill built for **real-scene photos, videos, and floor-plan inspection**, structured with progressive disclosure (`SKILL.md` + `references/`) and an extensible multi-school knowledge architecture.

---

## 核心特色

- **实战看图 / 看视频勘测 SOP**：发一段绕屋视频、几张现场照片或户型图即可直接触发勘测——先校准拍摄视角（区分门内向外 vs 门外向内拍，防止左青龙右白虎看反），再按**外局大势 $\rightarrow$ 门户动线 $\rightarrow$ 室内格局装修 $\rightarrow$ 卧室摆件绿植水景**四层输出诊断报告，并主动指出缺失机位与补拍建议。
- **高信噪比纯规则库，零冗余文件名噪音**：所有知识均提纯为“实景特征 $\rightarrow$ 吉凶断语 $\rightarrow$ 实操建议/边界”的实战条目，已将**视频去重账本**（`sources/ingested-videos.json`）与**日常实战规则库**（`references/*.md`）彻底解耦，避免视频编号和文件名污染回答或浪费上下文窗口。
- **多流派 / 多师源可扩展架构**：
  - 当前核心底座提炼自 `[实景形家·李清水]` 体系（基于 SHA256 去重后的 96 个独立实景科普视频）；
  - 通用实景规律直接融合沉淀；涉及某位老师或流派的特有模型、独门断语或口径差异时，以简短体系标签区分（如 `[实景形家·李清水]`，未来可顺滑接入 `[八宅]`、`[玄空飞星]` 等），不互相覆盖污染。
- **严守边界，不瞎编化解法**：只按知识库已有规则作答，未提供化解法的格局如实告知“建议避开/清理”，未收录的传统理气或细分盲区明确声明。

---

## 仓库结构

```text
fengshui-skill/
├── SKILL.md                                     # 主入口：看图/看视频实景勘测 SOP、多流派口径铁律与路由表
├── README.md                                    # 本说明文档
├── LICENSE                                      # MIT License
├── .gitignore                                   # 忽略系统临时文件及视频二进制文件
├── references/                                  # 高信噪比实战规则库（渐进式按需加载）
│   ├── core-principles-and-glossary.md          # 底层心法、镜头左右校准、多流派标签约定与形家术语速查
│   ├── external-environment-and-site.md         # 住宅/建筑外局、后靠明堂、水法绿化、形煞排查与左龙“从夯到拉”速断
│   ├── doors-and-interior-layout.md             # 入户门与动线、房梁/电梯/门冲、厨卫楼梯、暗堂/下沉客厅、装修与供奉
│   ├── bedroom-items-and-decor.md               # 卧室床位睡眠、摆件瑞兽避坑（拴马桩/避水兽等）、大象指南、绿植与养鱼水景
│   ├── business-dining-and-office.md            # 餐馆四象限、同排比堂三段法、坡道四位、回字门与牌坊路设、酒店银行与工位
│   ├── special-scenarios-and-selection.md       # 出行选酒店与护身、二手/法拍房、火情避险、面相/起名/福字/手相与宏观地形
│   └── coverage-and-gaps.md                     # 已覆盖维度盘点、待补充流派盲区清单与多师源增量融合规范
└── sources/                                     # 后台维护目录（日常看风水不加载）
    └── ingested-videos.json                     # 96 个独立实景视频（含去重别名）的 SHA256 增量去重账本
```

---

## 快速安装与使用

本仓库根目录即是一个标准的 Agent Skill 目录（含 `SKILL.md` 与 `references/`），兼容支持 `SKILL.md` 规范的 AI 编程与通用 Agent（如 **Antigravity**、**Claude Code**、**Codex**、**Cursor** 等）。

### 方式 1：使用 `skills` CLI 一键安装（推荐）

```bash
npx skills add Tsaiguohua/fengshui-skill
```

### 方式 2：Git Clone 安装为全局 Skill

- **Antigravity / 通用 `~/.agents/skills/`**：

```bash
git clone https://github.com/Tsaiguohua/fengshui-skill.git ~/.agents/skills/fengshui
```

- **Windows PowerShell**：

```powershell
git clone https://github.com/Tsaiguohua/fengshui-skill.git "$HOME\.agents\skills\fengshui"
```

- **仅用于单个项目**：将仓库克隆到项目根目录的 `.agents/skills/fengshui` 下即可。

安装完成后，可直接发送现场照片、绕屋视频、户型图或文字情景触发勘测，例如：
- *（附上客厅窗外与入户门照片/视频）* *“帮我看看这套房子整体风水怎么样，有没有硬伤，还需要补拍哪里？”*
- *（附上商铺门前街景）* *“我想租这个铺面开餐饮，帮我按‘堂深’和门前水势看看值不值得选。”*
- *“出差选酒店房间怎么挑？客厅鱼缸摆在阳台哪一侧比较合适？”*

---

## 覆盖范围与扩展路线

- **当前已全面覆盖**（`[实景形家·李清水]`）：选房优先级（外 > 内、木桶效应、先形后向、门为 NO.1）、住宅外局形煞（后靠/腰背弯路/明堂/蝠池/游龙/屋檐水口/动土/腾蛇/屋脊冲/船煞/黑洞车库/窟窿臂刀/头为畸形/大楼中空/火雷噬嗑/0字楼/剪刀煞/变压器/左龙五档速断）、入户门与室内格局（门对电梯/房梁穿门/拱形门/斜门歪道/子母门/楼梯下厨房/下沉客厅/三角玻璃厕所/落地窗/神像香桌）、卧室睡眠与摆件绿植养鱼、商业餐饮与办公工位（餐馆四象限/比堂三段/坡道四位/回字门/牌坊路设/酒店银行/金融出海/工位与会客）、出行选酒店与护身、捉交替与法拍房、离火运火情避险、面相阴阳与姓氏起名“音·象·用”、手写福字、当官/姻缘/手相戴戒指及宏观地形等。
- **待持续补充的流派与盲区**：罗盘二十四山精确度数、玄空飞星/八宅/三合水法/八字排盘等传统理气命理技法、万年历具体择日推算、厨卫水火细则、住宅八方缺角细则、楼层五行、阴宅风水，以及大部分已购住宅硬伤时的化煞改造法等。详见 [references/coverage-and-gaps.md](./references/coverage-and-gaps.md)。

后续向本地视频库补充其他风水老师或不同流派视频时，只需通过 `sources/ingested-videos.json` 完成 SHA256 去重后按体系标签增量融入 `references/` 即可。欢迎通过 Issue 或 PR 贡献同一或互补流派下的严谨整理。

---

## 内容来源与免责声明

1. **不含原视频文件**：本仓库仅包含提炼整理后的结构化文字规则与后台哈希去重账本，**不包含任何原始 `.mp4` 视频或音视频版权文件**。
2. **初始知识来源归属**：当前核心底座 `[实景形家·李清水]` 所整理的风水形法观察、模型与案例结论均源自原作者**李清水（不同时期账号水印：北京福居 / 清水福居 / 清水紫薇-地理 / 北京福居文化馆 / 自然李清水 / 形家李清水）**公开发布的科普视频内容，如有理解偏差请以原作者最新解释为准。
3. **免责提示**：本仓库仅供传统文化研究、空间环境观察与 AI Agent Skill 工程实践交流使用，请理性看待，切勿迷信，不构成任何购房、投资、医疗或法律决策依据。
