# JSONPath Evaluator

JSONPath表达式求值工具，用于查询和提取JSON数据。

## 功能
- 支持 JSONPath 标准表达式
- 支持通配符(*)、递归下降(..)、数组索引、过滤器(?(@.price<10))
- JSONPath 表达式快捷按钮
- 实时结果显示

## 语法参考

| 表达式 | 说明 |
|--------|------|
| $.store.book[*].author | 所有书的作者 |
| $..author | 递归查找所有author |
| $.store.book[0] | 第一本书 |
| $.store.book[-1] | 最后一本书 |
| $.store.book[?(@.price<10)] | 价格低于10的书 |