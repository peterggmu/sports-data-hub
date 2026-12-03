<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/peterggmu/sports-data-hub/main/assets/banner-dark.svg">
  <img src="https://raw.githubusercontent.com/peterggmu/sports-data-hub/main/assets/banner-light.svg" alt="sports-data-hub · 结构化参考数据" width="1200">
</picture>

<div align="center">

<sub>体育 · 文化 · 社会主题的结构化参考数据 &nbsp;/&nbsp; Structured reference data on sport, culture &amp; society</sub>

<br>

![datasets](https://img.shields.io/badge/datasets-07-3B4A5A?style=flat-square)
![records](https://img.shields.io/badge/records-1%2C937-3B4A5A?style=flat-square)
![format](https://img.shields.io/badge/format-CSV%20%2F%20JSON-3B4A5A?style=flat-square)
![license](https://img.shields.io/badge/license-CC%20BY%204.0-3B4A5A?style=flat-square)

<div align="left"><sub>徽章数值为 2026.12 快照，以 <a href="data/registry.json">data/registry.json</a> 为准 / Badge counts are a 2026.12 snapshot; the registry is authoritative.</sub></div>

</div>

<br>

---

## 01 &nbsp; 关于 / About

个人通用参考数据仓库：以体育数据为主，兼及文化、社会等主题的结构化参考数据。仓库名 `sports-data-hub` 是创建时的历史名称，按既定约定保留不变；实际内容已扩展为通用参考数据库，不以仓库名限定收录范围。

*A personal reference data repository: sport at its core, extending into culture and society. The name is historical and kept by convention — the scope is general-purpose, not limited to sport.*

<br>

## 02 &nbsp; 数据概览 / At a glance

| 领域 / Domain | 数据集 / Datasets | 记录 / Records | 占比 / Share |
| --- | ---: | ---: | ---: |
| 体育 / Sports | 5 | 1,521 | 78.5% |
| 文化 / Culture | 1 | 406 | 21.0% |
| 社会 / Society | 1 | 10 | 0.5% |
| **合计 / Total** | **7** | **1,937** | **100%** |

<sub>占比按记录数计算 · 数据快照 2026.12 · 以 data/registry.json 为准 / Share by record count; 2026.12 snapshot.</sub>

<br>

## 03 &nbsp; 快速取数 / Quick start

中央注册表是浏览全库的唯一入口——先查它，再取数据。

```bash
curl -sL https://raw.githubusercontent.com/peterggmu/sports-data-hub/main/data/registry.json \
  | jq -r '.datasets[] | "\(.id)\t\(.domain)\t\(.record_count)"'
```

直接读某个数据集的总表：

```python
import csv, io, urllib.request

url = ("https://raw.githubusercontent.com/peterggmu/sports-data-hub/main/"
       "data/normalized/olympic-host-elections/index.csv")
with urllib.request.urlopen(url) as r:
    rows = list(csv.DictReader(io.StringIO(r.read().decode("utf-8-sig"))))
print(len(rows), "records;", "columns:", list(rows[0]))
```

也可以 `git clone https://github.com/peterggmu/sports-data-hub.git` 后读本地 `data/normalized/<slug>/index.csv`。字段名与 ID 规则见 [`docs/data-dictionary.md`](docs/data-dictionary.md)。

*The central registry is the entry point. Every normalised dataset ships an index.csv plus JSON files validated against its schema.*

<br>

## 04 &nbsp; 组织方式：物理平铺 + 中央注册表 / Structure

- `data/normalized/` 下所有数据集**平铺存放，不设领域子目录**，保持路径短、结构扁平。
- 每个数据集的逻辑领域（体育 / 文化 / 社会）、记录数与各类路径，统一登记在中央注册表 [`data/registry.json`](data/registry.json)，实现「物理扁平、逻辑可分类」。
- 新增或更新数据集时，必须同步更新 `registry.json`，并使其中记录数与各目录 `index.csv` 保持一致。

<br>

## 05 &nbsp; 数据集清单 / Datasets

| 目录 / Dataset | 中文名 / Name | 领域 / Domain | 记录数 / Records |
| --- | --- | --- | --- |
| olympic-host-elections | 奥运会主办城市选举 | 体育 | 64 |
| world-cup-bid-votes | 2026 年世界杯申办投票 | 体育 | 203 |
| womens-world-cup-bid-votes | 2027 年女足世界杯申办投票 | 体育 | 207 |
| womens-world-cup-bid-venues | 2031/2035 女足世界杯申办赛场 | 体育 | 39 |
| u17-world-cup-2026-squads | 2026 卡塔尔 U17 世界杯参赛名单 | 体育 | 1008 |
| unesco-creative-cities | 联合国教科文组织创意城市 | 文化 | 406 |
| soviet-largest-cities | 苏联最大城市 | 社会 | 10 |

<br>

## 06 &nbsp; 目录结构 / Layout

```
sports-data-hub/
├── assets/               # README 头图与社交预览图
├── .github/
│   └── ISSUE_TEMPLATE/   # 数据勘误 / 新数据集建议 表单
├── data/
│   ├── registry.json     # 中央数据集注册表（领域、记录数、路径、更新日期）
│   ├── raw/              # 原始采集数据（只追加、不修改），按 来源/主题/日期 组织
│   ├── normalized/       # 标准化数据，唯一事实来源（平铺，不设领域子目录）
│   │   ├── olympic-host-elections/
│   │   ├── world-cup-bid-votes/
│   │   ├── womens-world-cup-bid-votes/
│   │   ├── womens-world-cup-bid-venues/
│   │   ├── u17-world-cup-2026-squads/
│   │   ├── unesco-creative-cities/
│   │   └── soviet-largest-cities/
│   └── schemas/          # JSON Schema 字段规范
└── docs/                 # 数据字典与规则说明
```

<br>

## 07 &nbsp; 分层规则 / Layers

1. **raw**：原样保存采集结果，永不覆盖，便于回溯重跑。
2. **normalized**：按 Schema 清洗后的记录，是唯一事实来源。每个数据集目录遵循统一的「实体目录标准构成」（必备 `index.csv` 总表、一个或多个 JSON 数据文件，并在 `data/schemas/` 有对应 Schema），详见 [`docs/data-dictionary.md`](docs/data-dictionary.md)。
3. **registry**：不存放数据本身，只登记数据集元信息与路径，是浏览和检索全库的入口。

<br>

## 08 &nbsp; 数据更新流程 / Update Workflow

1. 新数据先入 `data/raw/`；
2. 按 `docs/data-dictionary.md` 清洗，并通过 `data/schemas/` 下对应 Schema 校验；
3. 写入 `data/normalized/` 对应目录，同时更新该目录的 `index.csv`；
4. 在 `data/registry.json` 同步登记或更新该数据集的领域、记录数、路径与更新日期；
5. 提交信息写明数据范围与来源。

<br>

## 09 &nbsp; 文档与贡献 / Documents & Contributing

- 数据字典与 ID 规则：[`docs/data-dictionary.md`](docs/data-dictionary.md)
- 中央数据集注册表：[`data/registry.json`](data/registry.json)
- 贡献指南：[`CONTRIBUTING.md`](CONTRIBUTING.md)
- 奥运主办城市选举总表：[`data/normalized/olympic-host-elections/index.csv`](data/normalized/olympic-host-elections/index.csv)
- 2026 世界杯申办投票明细：[`data/normalized/world-cup-bid-votes/index.csv`](data/normalized/world-cup-bid-votes/index.csv)
- 2027 女足世界杯申办投票明细：[`data/normalized/womens-world-cup-bid-votes/index.csv`](data/normalized/womens-world-cup-bid-votes/index.csv)
- 2031/2035 女足世界杯申办赛场总表：[`data/normalized/womens-world-cup-bid-venues/index.csv`](data/normalized/womens-world-cup-bid-venues/index.csv)
- 2026 卡塔尔 U17 世界杯球员总表：[`data/normalized/u17-world-cup-2026-squads/index.csv`](data/normalized/u17-world-cup-2026-squads/index.csv)
- UNESCO 创意城市总表：[`data/normalized/unesco-creative-cities/index.csv`](data/normalized/unesco-creative-cities/index.csv)
- 苏联十大城市总表：[`data/normalized/soviet-largest-cities/index.csv`](data/normalized/soviet-largest-cities/index.csv)
- Schema 目录：[`data/schemas/`](data/schemas/)

**参与方式 / Get involved**

| 想做的事 | 入口 |
| --- | --- |
| 报告一条数据错误 | [提交数据勘误](https://github.com/peterggmu/sports-data-hub/issues/new/choose) |
| 建议收录新数据集 | [提交新数据集建议](https://github.com/peterggmu/sports-data-hub/issues/new/choose) |
| 直接提交数据更新 | 先读 [`CONTRIBUTING.md`](CONTRIBUTING.md)，再发 PR |

<br>

## 10 &nbsp; 许可与引用 / License & Citation

本仓库数据采用 [CC BY 4.0（署名 4.0 国际）](LICENSE) 许可。转载、改编或再发布时，请注明来源为 `peterggmu/sports-data-hub`、提供许可证链接，并说明是否作了修改。

*Licensed under CC BY 4.0. Please credit `peterggmu/sports-data-hub`, link the license, and indicate whether changes were made.*

> **建议引用格式 / Suggested citation**
>
> `peterggmu. sports-data-hub [DB/OL]. https://github.com/peterggmu/sports-data-hub, CC BY 4.0 (accessed YYYY-MM-DD).`

<br>

---

<div align="center"><sub>peterggmu &nbsp;·&nbsp; 开放数据 / Open Data &nbsp;·&nbsp; CC BY 4.0 &nbsp;·&nbsp; Set in plain Markdown.</sub></div>
