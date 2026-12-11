# pairwise-bookmark-migrate-budget

## 场景

从旧浏览器导出书签，导入新浏览器后文件夹全平铺在根目录

## 说明

这是一个业务项目，入口在 desktop/pipeline.py。请根据需求修复现有实现，并保持现有目录结构与接口约定。

## 接口

- prepare(items)：可选的批量预处理。
- process(batch, options=None)：处理一批业务记录，返回与 batch 等长的结果列表。
- reset()：清理跨批状态。
