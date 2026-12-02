# fengshui-skill

> 实景形家风水勘测与选址 Agent Skill（严格基于 96 个实景科普视频体系整理，遵循 `SKILL.md` 渐进式披露规范）
>
> A Chinese real-scene Feng Shui assessment & site-selection Agent Skill distilled strictly from 96 curated field-analysis videos, structured with progressive disclosure (`SKILL.md` + `references/`).

---

## 核心特色

- **严格忠于视频原貌**：知识体系全部提炼自作者**“李清水”**（不同时期账号水印：北京福居 / 清水福居 / 清水紫薇-地理 / 北京福居文化馆 / 自然李清水 / 形家李清水）公开发布的 **96 个独立实景风水科普视频**（原 98 个文件经 SHA256 校验去重 2 个完全一致副本）。
- **零外部体系混杂**：绝不从外部网络或通用知识库凭空拼凑视频未提及的玄空飞星、八宅游年、罗盘二十四山理气或通用化煞物。
- **逐条可溯源**：每条判断依据、吉凶断语与操作建议均标注原始视频文件名，方便回查核对；对视频仅指出避坑而未给出化解方案的格局，如实声明不编造化解法。
- **渐进式披露（Progressive Disclosure）**：主文件 [SKILL.md](./SKILL.md) 保持精炼，仅在匹配具体场景时按路由表按需加载 `references/` 下的专题文档，节省上下文窗口。
- **平台避审代称对照**：内置短视频平台常见避审表情与代称（如 `🐉/🐯/💧/💰/🏹/gf/米` 等）基于视频上下文的对照表，防止理解偏差。

---

## 仓库结构

```text
fengshui-skill/
├── SKILL.md                                     # Skill 主入口、触发描述、核心原则与场景路由表
├── README.md                                    # 本说明文档
├── LICENSE                                      # MIT License
├── .gitignore                                   # 忽略系统临时文件及视频二进制文件
└── references/                                  # 渐进式按需加载的专题知识库
    ├── core-principles-and-glossary.md          # 核心心法、站位/太极点定位法则、术语与代称表
    ├── external-environment-and-site.md         # 住宅选址、后靠明堂、收水绿化与外部形煞
    ├── doors-and-interior-layout.md             # 入户门、门对电梯、楼梯厨卫、暗堂、装修与供奉
    ├── bedroom-items-and-decor.md               # 卧室床位与睡眠、摆件象意（中国结/根雕/大象/拴马桩/避水兽等）、绿植与养鱼水景
    ├── business-dining-and-office.md            # 餐馆四象限、比堂与坡道四位、回字门与牌坊路设、酒店银行、公司与工位选址
    ├── special-scenarios-and-selection.md       # 出行选酒店、捉交替/法拍房、火情避险、面相与姓氏起名、福字/手相/宏观杂谈
    ├── video-index.md                           # 全部 96 个独立视频总索引（含 2 个去重副本记录）
    └── coverage-and-gaps.md                     # 已覆盖范围盘点、当前未覆盖盲区清单与迭代指南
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

安装完成后，直接在对话中描述具体场景即可触发（例如：*“帮我看看这套房窗外有屋脊冲和地下车库怎么判断”*、*“出差选酒店房间要注意什么”*、*“办公室工位左右怎么挑”*、*“鱼缸摆在客厅哪一侧合适”*）。

---

## 覆盖范围与当前边界

- **已全面覆盖**：选房优先级（外 > 内、木桶效应、先形后向、门为 NO.1）、住宅外局形煞（后靠/腰背弯路/明堂/蝠池/游龙/屋檐及水口收水/动土/腾蛇/屋脊冲/船煞/黑洞车库/窟窿臂刀/头为畸形/大楼中空/火雷噬嗑/0字楼/剪刀煞/变压器/左龙五档“从夯到拉”速断等）、入户门与室内格局（门对电梯/房梁穿门/拱形门/斜门歪道/楼梯下厨房/下沉客厅/三角玻璃厕所/落地窗修正/神像香桌供奉）、卧室睡眠与摆件动植物（镜子照床/中国结/枯木根雕/拴马桩/避水兽/空心带五官器物/大象/金镶玉竹/龙柏/龟背竹/散尾葵/爬藤/养鱼四象与静水做收）、商业餐饮与办公工位选址（餐馆四象限/比堂三段/坡道四位/回字门/牌坊与马路六设施/酒店凹凸纳气/金融与出海选址/工位与会客）、出行选酒店与护身、捉交替与法拍房、离火大运火情避险、面相阴阳与姓氏起名“音·象·用”、新年手写福字、当官/姻缘/手相戴戒指、宏观城市地形与果蔬观象等。
- **尚未覆盖（已知盲区）**：罗盘二十四山具体度数测量、玄空飞星/八宅/三合水法/八字排盘等传统理气命理技法、万年历具体择日推算、厨卫水火冲克细节、住宅八方缺角细则、楼层五行与阴宅风水、以及大部分已购住宅硬伤时的替代化煞物等（待续预告另包括大象耳尾、餐馆厕所宾客位、三四七八九边形与堂高堂大案例）。详见 [references/coverage-and-gaps.md](./references/coverage-and-gaps.md)。

欢迎通过 Issue 或 PR 补充同一实景体系下的遗漏细节或纠错。

---

## 内容来源与免责声明

1. **不含原视频文件**：本仓库仅包含基于实景科普视频画面、字幕与口播整理而成的结构化文字规则与索引，**不包含任何原始 `.mp4` 视频或音视频版权文件**。
2. **知识来源归属**：Skill 中所整理的风水形法观察、术语与案例结论均源自原作者**李清水（北京福居 / 清水福居 / 清水紫薇-地理 / 北京福居文化馆 / 自然李清水 / 形家李清水）**公开发布的科普视频内容，如有原片理解偏差请以原视频及作者最新解释为准。
3. **免责提示**：本仓库仅供传统文化研究、空间环境观察与 AI Agent Skill 工程实践交流使用，请理性看待，切勿迷信，不构成任何购房、投资、医疗或法律决策依据。
