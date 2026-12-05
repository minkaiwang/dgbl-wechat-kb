# 数字游戏学习研究 · 公众号全文知识库

<p align="center">
  <img src="docs/assets/readme-overview.svg" width="100%" alt="数字游戏学习研究公众号全文知识库 v0.3.0 概览：555 篇 Markdown 正文，覆盖 2024 至 2026 年，累计 215 万字，原创文字采用 CC BY-NC 4.0，原图不公开">
</p>

<p align="center">
  <a href="https://github.com/minkaiwang/dgbl-wechat-kb/actions/workflows/ci.yml"><img src="https://github.com/minkaiwang/dgbl-wechat-kb/actions/workflows/ci.yml/badge.svg" alt="CI status"></a>
  <a href="https://github.com/minkaiwang/dgbl-wechat-kb/releases/latest"><img src="https://img.shields.io/badge/Release-v0.3.0-1E7458?style=flat-square" alt="Release v0.3.0"></a>
  <a href="docs/catalog.md"><img src="https://img.shields.io/badge/Articles-555%20(%2B80)-124E8C?style=flat-square" alt="Articles 555 (+80)"></a>
  <a href="docs/dataset.md"><img src="https://img.shields.io/badge/Corpus-2.15M%20Chars-B67714?style=flat-square" alt="Corpus 2.15M Chars"></a>
  <a href="TEXT-LICENSE.md"><img src="https://img.shields.io/badge/Text-CC%20BY--NC%204.0-9B4C62?style=flat-square" alt="Text CC BY-NC 4.0"></a>
  <a href="DATA-LICENSE.md"><img src="https://img.shields.io/badge/Metadata-CC%20BY%204.0-2B8A9E?style=flat-square" alt="Metadata CC BY 4.0"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code-MIT-4E6B3A?style=flat-square" alt="Code MIT"></a>
</p>

<p align="center">
  <a href="#-下载-v030-数据集">📦 下载数据集</a>
  · <a href="#-语料全景与增长统计">📊 语料可视化</a>
  · <a href="docs/catalog.md">📚 浏览全部 555 篇</a>
  · <a href="#-快速上手指南">⚡ 快速上手</a>
  · <a href="#-许可与权利边界">⚖️ 许可口径</a>
  · <a href="#-引用本数据集">🎓 学术引用</a>
</p>

---

本仓库将微信公众号 **「数字游戏学习研究」** 的公开论文精读与专题文章，系统整理为**可追溯、可检索、可复现**的中文开放全文知识库。

**v0.3.0（2026-12-05）** 较 v0.2.0 净增 **+80 篇**最新公开文章，现已连续收录公开合集位置 **1–555** 的全部 **555 篇 Markdown 正文**（覆盖 `2024-07-11` 至 `2026-12-05`，累计约 **215 万字 / 6.40 MB**），配套提供结构化全文 JSONL、轻量元数据（JSONL / CSV）、JSON Schema、`llms.txt` 代理检索索引、质量审计报告与确定性 Release 打包代码。每篇文章均保留稳定文章 ID、发布时间、作者网名 **“靓点迷人”** 与微信原文链接。

> [!IMPORTANT]
> **公开边界与素材说明**：Release 的核心交付物是公众号文章全文数据集与知识库；仓库内脚本用于持续维护与独立复现。为严守第三方版权边界，**公开仓库与 Release 均不包含原始图片**（论文图表、期刊封面、配图等均在正文中转为规范的文字占位符，原图保留于本地私有归档或微信原文）。

---

## ✨ v0.3.0 更新亮点

- **规模跃升至 555 篇（+80 篇）**：补齐 `2026-08-15` 至 `2026-12-05` 期间发布的全部 80 篇公开文章（合集位置 `476–555`，编号推进至 `#562`）。
- **深度精读内容升级**：最新入库的 `552–555` 篇（对应公众号 `#559`–`#562`）采用升级版 6 步论文详略骨架，篇均超过 **5,100 字**，结构化呈现研究立题、游戏设计机制、实验对照、关键统计指标、证据边界与研究启示。
- **全量自动门禁零错误**：全部 555 篇通过 `qa_status: pass`、CC BY-NC 4.0 许可核对、敏感信息与邮箱零泄露扫描、图片占位符逐篇计数一致性核验以及 Git 全历史安全扫描。

<details>
<summary><strong>🔥 点击展开：v0.3.0 最新入库的 5 篇精选推文直达</strong></summary>

| 合集位置 | 期号 | 发布日期 | 栏目 | 标题（本地全文） | 微信原文 |
|---:|---:|:---:|:---:|---|---|
| 555 | #562 | 2026-12-05 | 数字游戏学习 | [玩游戏、建模再3D打印，能帮数学老师对齐课标吗？](docs/articles/2026/0555-wx-2247503763-1.md) | [查看原文](https://mp.weixin.qq.com/s?__biz=MzIyMjE3NTMyNw%3D%3D&mid=2247503763&idx=1&sn=6384e77d17691b99301e6a2e0e503d5a) |
| 554 | #561 | 2026-12-04 | 严肃游戏 | [打完“压力游戏”去检伤，急救员更稳还是更慌？](docs/articles/2026/0554-wx-2247503762-1.md) | [查看原文](https://mp.weixin.qq.com/s?__biz=MzIyMjE3NTMyNw%3D%3D&mid=2247503762&idx=1&sn=b5006e3f81054a183b6e0867788a9932) |
| 553 | #560 | 2026-12-03 | 数字游戏学习 | [用 GenAI 写《洞穴奇案》剧本杀，法学生真能玩出好成绩吗？](docs/articles/2026/0553-wx-2247503761-1.md) | [查看原文](https://mp.weixin.qq.com/s?__biz=MzIyMjE3NTMyNw%3D%3D&mid=2247503761&idx=1&sn=c4aa827db38f3932e8d4f4957fa5103d) |
| 552 | #559 | 2026-12-02 | 数字游戏学习 | [用 RPG 隐喻带小学生做 STEM 项目，哪些探究环节真管用？](docs/articles/2026/0552-wx-2247503545-1.md) | [查看原文](https://mp.weixin.qq.com/s?__biz=MzIyMjE3NTMyNw%3D%3D&mid=2247503545&idx=1&sn=19bb199e75567b7f5a6f67754e887a1a) |
| 551 | #558 | 2026-12-01 | 数字游戏学习 | [答对就加速：把初中化学概念放进赛车游戏](docs/articles/2026/0551-wx-2247503413-1.md) | [查看原文](https://mp.weixin.qq.com/s?__biz=MzIyMjE3NTMyNw%3D%3D&mid=2247503413&idx=1&sn=a587aa251f3314c747463646394b5349) |

> 完整目录请访问 [docs/catalog.md](docs/catalog.md)（全部 555 篇按日期倒序排列）。

</details>

---

## 📊 语料全景与增长统计

<p align="center">
  <img src="docs/assets/readme-analytics.svg" width="100%" alt="数字游戏学习研究知识库 v0.3.0 年度收录分布与核心栏目分布统计图：2024年17篇、2025年293篇、2026年245篇；数字游戏学习353篇、游戏化学习111篇等">
</p>

| 核心指标 | v0.2.0（2026-08-15） | **v0.3.0（2026-12-05）** | 变化 |
|---|---:|---:|---:|
| Markdown 全文篇数 | 475 篇 | **555 篇** | **+80 篇** |
| 公开合集连续位置 | 1–475 | **1–555** | 连续无断层 |
| 发布时间跨度 | 2024-07-11 至 2026-08-14 | **2024-07-11 至 2026-12-05** | 跨 3 个年度 |
| Markdown 总规模 | 约 5.93 MB | **约 6.40 MB（215 万字）** | **+0.47 MB** |
| 去重图像源 / 占位符位置 | 7,168 / 14,334 | **7,581 / 14,750** | +413 / +416 |
| 公开原图数量 | 0 | **0** | 严格零原图 |
| 重复稳定 ID / 重复 URL | 0 / 0 | **0 / 0** | 零重复 |
| 自动 QA 待复核篇数 | 0 | **0** | 100% 通过 |

> [!NOTE]
> `image_count` 表示单篇文章内**去重后的图像源数量**，`image_occurrence_count` 表示正文中**图像占位符实际出现位置总数**；同一张提示图标或分割图在文内重复出现时，两者数值不同。

---

## 📦 下载 v0.3.0 数据集

### 1. 全文知识库（含 555 篇 Markdown 与完整正文）

| 资产文件 | 适用场景 | 下载链接 |
|---|---|---|
| **全文 ZIP 包** | 一次获取 555 篇 Markdown、全文 JSONL、Schema、目录、许可与 Manifest | [下载全文 ZIP](https://github.com/minkaiwang/dgbl-wechat-kb/releases/download/v0.3.0/dgbl-wechat-fulltext-v0.3.0.zip) |
| **全文 JSONL** | RAG 检索增强、语义向量化、主题建模（LDA/BERTopic）与 NLP 流水线 | [下载全文 JSONL](https://github.com/minkaiwang/dgbl-wechat-kb/releases/download/v0.3.0/dgbl-wechat-fulltext-v0.3.0.jsonl) |
| **全文 JSON Schema** | 自动校验单条全文记录的字段结构与许可状态 | [下载全文 Schema](https://github.com/minkaiwang/dgbl-wechat-kb/releases/download/v0.3.0/dgbl-wechat-fulltext-v0.3.0.schema.json) |

### 2. 轻量元数据（不含正文，秒级加载）

| 资产文件 | 适用场景 | 下载链接 |
|---|---|---|
| **元数据 ZIP 包** | 一次获取 JSONL、CSV、Schema、许可与 Manifest | [下载元数据 ZIP](https://github.com/minkaiwang/dgbl-wechat-kb/releases/download/v0.3.0/dgbl-wechat-metadata-v0.3.0.zip) |
| **元数据 JSONL** | 文献知识图谱、目录服务与程序批处理 | [下载 JSONL](https://github.com/minkaiwang/dgbl-wechat-kb/releases/download/v0.3.0/dgbl-wechat-metadata-v0.3.0.jsonl) |
| **元数据 CSV** | Excel、SPSS、R 直接打开进行文献计量与人工筛选（UTF-8 BOM） | [下载 CSV](https://github.com/minkaiwang/dgbl-wechat-kb/releases/download/v0.3.0/dgbl-wechat-metadata-v0.3.0.csv) |
| **元数据 JSON Schema** | 字段约束与二次开发校验 | [下载 Schema](https://github.com/minkaiwang/dgbl-wechat-kb/releases/download/v0.3.0/dgbl-wechat-metadata-v0.3.0.schema.json) |

全部 7 个数据资产均可通过 [SHA256SUMS.txt](https://github.com/minkaiwang/dgbl-wechat-kb/releases/download/v0.3.0/SHA256SUMS.txt) 逐文件核验完整性；发布前门禁审计详见 [`reports/public-release-v0.3.0.md`](reports/public-release-v0.3.0.md)。

---

## ⚡ 快速上手指南

| 你的角色 | 推荐入口 | 典型用法 |
|---|---|---|
| **教育技术 / DGBL 研究者** | [全文目录](docs/catalog.md) · [元数据 CSV](https://github.com/minkaiwang/dgbl-wechat-kb/releases/download/v0.3.0/dgbl-wechat-metadata-v0.3.0.csv) | 按主题、年份与栏目快速追踪前沿实证与综述，直达微信原文核对图表 |
| **AI / RAG / Agent 开发者** | [`docs/llms.txt`](docs/llms.txt) · [全文 JSONL](https://github.com/minkaiwang/dgbl-wechat-kb/releases/download/v0.3.0/dgbl-wechat-fulltext-v0.3.0.jsonl) | 零清洗接入本地知识库或 RAG，保留 `article_id` 与 `source_url` 做来源溯源 |
| **游戏设计师 / 一线教师** | `scripts/search_kb.py` · [MkDocs 站点](docs/index.md) | 检索“桌游 / 密室逃脱 / 生成式 AI / 认知负荷 / 动机”等机制与课堂落地案例 |

<details>
<summary><strong>💻 点击展开：Python 加载全文 JSONL 与本地关键词检索示例</strong></summary>

```python
import json
from pathlib import Path

records = [
    json.loads(line)
    for line in Path("dgbl-wechat-fulltext-v0.3.0.jsonl")
    .read_text(encoding="utf-8")
    .splitlines()
]

print(f"共加载 {len(records)} 篇全文，最新一篇：{records[-1]['title']}")

# 按关键词检索并保留来源溯源字段
hits = [r for r in records if "生成式AI" in r["body_markdown"] or "GenAI" in r["body_markdown"]]
for item in hits[:5]:
    print(f"- [{item['published_at'][:10]}] {item['display_title']} -> {item['source_url']}")
```

本地命令行全文搜索（仓库根目录执行）：

```powershell
uv run python scripts/search_kb.py "严肃游戏" --limit 10
```

</details>

<details>
<summary><strong>📂 点击展开：仓库目录结构与单条记录 Schema 示例</strong></summary>

```text
docs/articles/                 555 篇按年份（2024/2025/2026）组织的 Markdown 正文
docs/assets/                   原创 README 概览与统计信息图（SVG）
docs/catalog.md                可点击的 555 篇全文目录
docs/catalog-public.md         轻量公开元数据目录
docs/llms.txt                  面向检索代理的轻量全库索引
data/articles.jsonl            含本地路径、摘要片段与审计字段的机器检索索引
data/article-metadata.jsonl    不含正文的轻量公开元数据
data/content-license.json      机器可读的正文 CC BY-NC 4.0 授权范围清单
reports/                       完整性、权利、脱敏、QA 与各版本发布审计报告
scripts/                       合集发现、导入、授权、构建、检索、QA 与确定性 Release 工具
tests/                         覆盖导入、构建、Schema、权限与确定性打包的自动化测试
```

单条公开元数据示例（完整字段定义见 [数据集说明](docs/dataset.md)）：

```json
{
  "schema_version": 2,
  "article_id": "wx-2247503763-1",
  "position": 555,
  "issue_no": 562,
  "author": "靓点迷人",
  "licensor": "靓点迷人",
  "content_rights": "CC-BY-NC-4.0",
  "content_license_url": "https://creativecommons.org/licenses/by-nc/4.0/",
  "asset_rights": "pending_review"
}
```

</details>

---

## 🔄 从公众号到开放知识库

```mermaid
flowchart LR
    A["微信公众号公开合集<br/>(位置 1–555)"] --> B["私有原始归档<br/>(HTML · 原图 · 日志)"]
    B --> C["正文转换与来源核对<br/>(稳定 ID · 原文 URL)"]
    C --> D["授权 · 脱敏 · 占位符门禁<br/>(0 原图 · 0 邮箱泄露)"]
    D --> E["555 篇 Markdown 全文<br/>(约 215 万字)"]
    E --> F["全文 JSONL · CSV · llms.txt<br/>确定性 ZIP + SHA256"]
    F --> G["GitHub v0.3.0 Release"]
```

原始 HTML、接口响应、日志与原图均严格保留在维护者本地相邻的 `private-archive/` 中，**绝不进入 Git 工作树或提交历史**；公开仓库只接收通过许可、隐私、安全与内容门禁的文字、索引与审计材料。

---

## ⚖️ 许可与权利边界

| 内容类别 | 许可协议 / 状态 | 说明文件 |
|---|---|---|
| 555 篇文章中“靓点迷人”创作的原创文字 | **CC BY-NC 4.0**（署名-非商业性使用） | [`TEXT-LICENSE.md`](TEXT-LICENSE.md) |
| 公开元数据、项目说明、信息图与审计材料 | **CC BY 4.0**（署名） | [`DATA-LICENSE.md`](DATA-LICENSE.md) |
| 仓库内软件代码与测试脚本 | **MIT License** | [`LICENSE`](LICENSE) |
| 原图、论文图表、期刊封面、照片等第三方素材 | **不随正文再许可**；未进入公开仓库 | [`RIGHTS.md`](RIGHTS.md) |

> [!TIP]
> **规范使用方式**：引用或二次整理单篇文章文字时，请署名 **“靓点迷人”**，保留 CC BY-NC 4.0 许可链接、本仓库链接与对应文章的 `source_url`，并标明是否经过摘要、翻译或修改；如需核对原论文图表，请通过 `source_url` 回到微信原文或原期刊论文。

---

## 🔍 完整性口径与持续更新计划

- **当前收录边界**：本版本完整覆盖已发现的公开合集位置 **1–555**（最大编号 `#562`）。历史主页截图（同期合集 474 篇、主页显示 486 篇）留存的 12 篇历史差额，以及编号 `3`、`94`、`435` 待核对、`356–364` 高度疑似一次性跳号、编号 `246` 对应两篇不同正文帖子等口径均保持透明记录，详见 [`reports/completeness-reconciliation.md`](reports/completeness-reconciliation.md)。
- **常规更新节奏**：每累计新增 **25 篇**经授权、通过审计且可公开的推文，常规更新一次仓库与数据集 Release；纠错、隐私、撤稿或权利问题不等待批次，确认后立即处理。

| 当前基线 | 常规更新触发条件 | 下一批次目标 | 每批同步交付内容 |
|---:|---:|---:|---|
| **555 篇（v0.3.0）** | 累计新增 25 篇 | **580 篇** | Markdown 全文、元数据、索引、许可清单、QA、站点与确定性 Release 数据包 |

---

## 🧪 本地复现与验证

```powershell
git clone https://github.com/minkaiwang/dgbl-wechat-kb.git
cd dgbl-wechat-kb
uv sync --frozen --python 3.12 --extra test
uv run ruff check .
uv run pytest
uv run python scripts/validate_public_release.py --history
uv run python scripts/build_release_assets.py --output dist --version 0.3.0
$env:NO_MKDOCS_2_WARNING='true'; uv run mkdocs build --strict
```

Release 资产采用确定性构建：相同输入和版本号在任意环境均产出逐字节一致的 JSONL、CSV、Schema、ZIP 与 SHA256。

---

## 🎓 引用本数据集

如果本知识库支持了你的论文、综述、教学或系统原型，欢迎按以下格式引用（机器可读信息见 [`CITATION.cff`](CITATION.cff)）：

> 靓点迷人（2026）。数字游戏学习研究 · 公众号全文知识库（v0.3.0）[数据集]。GitHub。https://github.com/minkaiwang/dgbl-wechat-kb

<details>
<summary><strong>📄 点击展开：BibTeX 引用格式</strong></summary>

```bibtex
@dataset{dgbl_wechat_kb_2026,
  author       = {靓点迷人},
  title        = {数字游戏学习研究 · 公众号全文知识库},
  version      = {0.3.0},
  year         = {2026},
  month        = dec,
  publisher    = {GitHub},
  url          = {https://github.com/minkaiwang/dgbl-wechat-kb}
}
```

</details>
