# Python：statistics，平均数中位数不用手写

```python
import statistics as st

data = [2, 4, 4, 4, 5, 5, 7, 9]
print(st.mean(data))    # 5.0 平均数
print(st.median(data))  # 4.5 中位数
print(st.mode(data))    # 4 众数
print(st.stdev(data))   # 2.138... 样本标准差
print(st.pstdev(data))  # 2.0 总体标准差

# 分位数：把数据切成 4 份
print(st.quantiles(data, n=4))  # [4.0, 4.5, 5.5]
```

- `stdev` 是样本标准差（除以 n-1），`pstdev` 是总体标准差（除以 n），选错结果会差一截。
- 收入、响应时间这类偏态数据，中位数比平均数更能代表"典型值"。
- 简单统计用标准库就够，不必为一个 mean 引入 numpy/pandas。
