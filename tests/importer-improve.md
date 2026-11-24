# Importer 优化建议

来源：2026-11-24 入库 CLQCD `Cai:2026xja`（arXiv:2603.01846）时实际遇到的问题，按优先级排列。

## 1. 修正衰变常数章节的标题与归属（文档）

`observable-naming.md` §3 的标题是 "Decay Constants, Quark Masses, and Bag Parameters (No Transition)"，但按 §1.1 rule 7，衰变常数使用 `<pid>.2.0` 通道（真空末态），只有夸克质量和袋参数用 `no-transition`。建议去掉标题里的 "(No Transition)"，并在表前一句话区分两类键。本次新增 `fB`/`fB*`/... 时，标题会让人误以为应挂 `no-transition`。

## 2. 新理论组的登记清单（SKILL.md）

新建顶层理论组不只建目录。本次需要同步修改：

- `defs.py` 的 `THEOGROUP`（导航）
- `README.md` 的 Supported Groups 表
- `file-index.md` 的大合作组示例
- `<group>/<year>/<group>@<year>.json` 年度索引

建议在 SKILL.md 的 "Add a new paper" 流程里加一个 new-group checklist，并加测试断言：`THEOGROUP` 中每个组在 `theo-data/<group>/` 下存在，年度索引里的每个 file_id 都能解析到实际文件。

## 3. Registry lint（脚本或测试）

`particle-naming.md` 的表格既是文档又是 validator 的注册表，但目前没有一致性检查。建议 lint：

- 同一 `(core, ig, jpc)` 类内 serial 随质量递增（缺质量的行除外）；
- 合法 pid 在表中只出现一次；
- antiparticle 行成对出现（case swap），自共轭态除外；
- 质量列非数字且不是 `—` 时报错（现在会静默降级为 non-orderable）。

本次新增 8 个 `B*`/`B_s*`/`B_c*` 行，目前只靠肉眼保证。

## 4. PDG 查询工具或内置 CSV

registry 声明质量/宽度来自 `particle2026.csv`（particle 1.1.0），但仓库里没有该文件，`.venv` 也没装 `particle`；本次只能临时 `curl` GitHub raw。建议 vendored 该 CSV，或加 `scripts/pdg-lookup.py`（输入 PDG 名/ID，直接输出 registry 行），减少手抄和版本漂移。

## 5. 年度索引的生成与校验

索引目前完全手改，月份键、排序和文件存在性都容易出错。建议：

- `scripts/index-rebuild.py` 扫描 `<group>/<year>/<month>/` 重建索引；
- 校验键为 `01`–`12`、file_id 对应文件存在、月内按 arXiv v1 日期排序。

## 6. 可观测名称的软校验

validator 不检查 `name` 是否在 `observable-naming.md` §3 中定义，拼错也能通过。建议做 soft warning（白名单 + `aN_FF`、条件 `[...]`、参数标签 `(...)` 的例外），至少覆盖本次新增的 `fBc*`、`fUpsilon`、`feta_b` 等符号。本次一次新增 24 个符号，人工核对成本高。

## 7. 误差拆分与舍入检查

本次 `stat ⊕ syst` 与摘要表总误差存在 0.01–0.06 的舍入差（如 `fB*`：4.14 vs 4.2；`mBs`：0.00236 vs 0.0023）。建议 `common.py` 提供解析 `189.8(3.5)` / `189.8(3.5)(1.9)` 的 helper，并在组装 group 时输出 "quadrature vs printed" 报告，便于在 note 里注明 "up to rounding"。

## 8. CLI 参数别名（小）

`arxiv-ext.py` 只接受 `--output_dir`，写成 `--output-dir` 会直接报 usage。建议 argparse 同时注册连字符和下划线别名。