<div align="center">

# 贡献指南 / Contributing

<sub>把散落的事实整理成可复用的数据 · 一起守住这份数据的一致性</sub>

<br>

<sub>*Turning scattered facts into reusable data — help keep the collection consistent.*</sub>

</div>

<br>

---

## 01 &nbsp; 三种参与方式 / Ways to contribute

| 方式 / Way | 入口 / Entry | 说明 / Notes |
| --- | --- | --- |
| 报告数据错误 / Report an error | [数据勘误表单](https://github.com/peterggmu/sports-data-hub/issues/new/choose) | 提供数据集 slug、记录 `id`、字段、当前值与可核对的来源出处 |
| 建议新数据集 / Propose a dataset | [新数据集建议表单](https://github.com/peterggmu/sports-data-hub/issues/new/choose) | 说明领域、数据来源与收录价值 |
| 提交数据更新 / Submit data | 直接发 Pull Request | 先读第 02、03 节与 [数据字典](docs/data-dictionary.md) |

*For corrections or dataset proposals, open an issue using the templates. For data updates, send a PR after reading the rules below.*

<br>

## 02 &nbsp; 提交前必读 / Before you start

本仓库的规范以 [README](README.md) 与 [数据字典](docs/data-dictionary.md) 为准，以下是速查清单：

1. **raw 层只追加**：原始采集结果按 `data/raw/self-collected/<数据集 slug>/<日期>` 存放，永不覆盖，便于回溯重跑。
2. **normalized 是唯一事实来源**：按 Schema 清洗后的记录才是正式数据；每个数据集目录必须满足「实体目录标准构成」——必备 `index.csv` 总表、一个或多个 JSON 数据文件，并在 `data/schemas/` 下有对应 Schema。
3. **注册表必须同步**：`data/registry.json` 中登记 `domain`、`record_count`、`normalized_dir`、`index_path`、`schema_path`、`raw_dir`；`index.csv` 的数据行数必须与 `record_count` 完全一致。不允许出现未登记的 normalized 数据集目录。
4. **ID 一经分配不可更改**：统一使用小写英文 slug，实体改名时只修改名称字段；各数据集的 ID 格式见数据字典「ID 规则」。
5. **字段规范**：暂缺字段统一填 `null`，不留空字符串、不自行编造；日期用 `YYYY-MM-DD`，日期时间用带时区偏移的 ISO 8601。
6. **提交信息写明数据范围与来源**（README 第 08 节要求）。

<br>

## 03 &nbsp; 数据更新五步 / Update workflow

1. 新数据先入 `data/raw/`；
2. 按 `docs/data-dictionary.md` 清洗，并通过 `data/schemas/` 下对应 Schema 校验；
3. 写入 `data/normalized/` 对应目录，同时更新该目录的 `index.csv`；
4. 在 `data/registry.json` 同步登记或更新该数据集的领域、记录数、路径与更新日期；
5. 提交信息写明数据范围与来源。

<br>

## 04 &nbsp; 许可 / License

本仓库数据采用 [CC BY 4.0（署名 4.0 国际）](LICENSE) 许可。转载、改编或再发布时，请注明来源为 `peterggmu/sports-data-hub`、提供许可证链接，并说明是否作了修改。

*Licensed under CC BY 4.0. Please credit `peterggmu/sports-data-hub`, link the license, and indicate whether changes were made.*

<br>

---

<div align="center"><sub>数据勘误与建议统一走 Issues · 感谢让这份数据更可靠</sub></div>
