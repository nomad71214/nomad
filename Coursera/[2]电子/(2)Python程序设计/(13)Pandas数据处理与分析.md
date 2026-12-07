---
cssclasses:
  - nomad-note
---

# Pandas数据处理与分析

- [本章要点](#本章要点)
- [13.1 Series 与 DataFrame](#13.1%20Series%20与%20DataFrame)
- [13.2 读取与查看数据](#13.2%20读取与查看数据)
- [13.3 选择与筛选](#13.3%20选择与筛选)
- [13.4 商店销售额](#13.4%20商店销售额)
- [课件位置](#课件位置)

## 本章要点

- Series 是带索引的一维序列, DataFrame 是带行列标签的二维表
- `head()` 默认取前5行, 布尔条件可筛选行
- 从同一张表中取出两列相乘, 可按行计算销售额

## 13.1 Series 与 DataFrame

规则13-1 `data['Sales']` 返回一列 Series, 仍带原表的行索引
规则13-2 `data[['Sales', 'Price']]` 返回包含两列的 DataFrame
规则13-3 两个 Series 运算时按索引对齐
同一张表的 `Sales` 和 `Price` 具有相同的行索引

## 13.2 读取与查看数据

规则13-4 `pd.read_csv(filename)` 读取 CSV 并返回 DataFrame
规则13-5 `head()` 取前5行, `tail()` 取后5行
规则13-6 `data.shape` 给出行数和列数, `data.columns` 给出列名

## 13.3 选择与筛选

规则13-7 `loc` 按标签选择, `iloc` 按整数位置选择
标签切片通常包含结束标签, 位置切片不包含结束位置
规则13-8 `data['Sales'] > 100` 生成与原表行索引对应的布尔序列
把该序列传给 `data[条件]`, 就得到条件为真的行
组合条件时用 `&` 或 `|`, 每个比较表达式分别加括号

## 13.4 商店销售额

例13-1: 从销量和单价计算销售额, 再分别导出两种筛选结果

```python
import pandas as pd

data = pd.read_csv('store_sales.csv')
data['Revenue'] = data['Sales'] * data['Price']
print(data.head())

high_sales = data[data['Sales'] > 100]
high_revenue = data[data['Revenue'] > 500]
high_sales.to_csv('high_sales.csv', index=False)
high_revenue.to_csv('high_revenue.csv', index=False)
```

两个条件分别作用于原表, 因此低销量商品也可能进入高销售额表
题目要求高于阈值, 销量等于100或销售额等于500时不入选
筛选保留原行索引供显示, 导出时用 `index=False` 省略索引列
`index=False` 是为匹配 HW11_2 示例表格补充的参数

## 课件位置

Python14 第16页讲 Series 运算, 第20至21页讲取列与布尔索引
第22至23页讲文件读写, 第25页讲查看数据
第26至30页讲选择与筛选
