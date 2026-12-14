# modeltrace-bank

模型数字指纹库的构建产物（公开镜像）。线上站点的 `bank_sync.php` 从这里匿名拉取，
所以本仓库不含任何凭据。

- `unified_bank.json` — 当前线上库
- `history/index.json` — 版本索引
- `history/<id>.json` — 历史快照（供回滚）

由 `aabao325/aabao-tools` 的 `.github/workflows/rebuild-bank.yml` 自动生成。
每次构建全量替换（force push），**请勿手动修改或提交 PR**。
