# 冷藏中转换柜后的托盘索赔

## 数据约定

托盘拆分保留 sourcePallet。交接单的换柜判断看 fromBox、toBox 和 kind，换封不改变柜。occurred 以航程开始后经过分钟计，received 以同样口径记服务器收件时刻。货值整数分。货权分别按交接双方确认的时间区间提交。

资料为本地合成记录。表与表通过各自辖域的标识关联，缺失值用 JSON `null` 表示。字段字典里的 `int` 表示整数，`text` 表示字符串，`@表名` 表示引用对应表的一条记录。

- `pallets` 包含 `id`, `lot`, `sourcePallet`, `units`, `valueEach`, `commercial`。
- `transfers` 包含 `id`, `pallet`, `kind`, `fromBox`, `toBox`, `occurred`, `received`, `carrier`, `replaces`。
- `thermographs` 包含 `id`, `box`, `from`, `to`, `code`。
- `receiving` 包含 `id`, `pallet`, `accepted`, `refused`, `missing`, `at`。
- `inspections` 包含 `id`, `pallet`, `receiving`, `coveredUnits`, `damage`, `at`。
- `risk_evidence` 包含 `id`, `commercial`, `party`, `from`, `to`, `transfer`。
- `payments` 包含 `id`, `inspection`, `payer`, `party`, `cents`, `at`。

## 使用资料

使用 Node.js 22.23.4。读取资料及检查关联只用 Node.js 自带模块。

```sh
npm ci --offline --ignore-scripts
npm test
npm run sample
```

`npm run sample -- pallets` 只输出指定表。读取程序输出原始资料，可用于本地重放，记录的出现顺序以各来源说明为准。
