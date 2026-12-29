# Linux：cut，按列切文本

```bash
# /etc/passwd 以冒号分隔，取第 1 列（用户名）
cut -d: -f1 /etc/passwd

# 取第 1 和第 3 列
cut -d: -f1,3 /etc/passwd

# 按字符位置切：每行前 10 个字符
cut -c1-10 file.txt

# CSV 取第二列（简单场景，字段里没有逗号时）
cut -d, -f2 data.csv
```

- `-d` 指定分隔符（只能是单个字符），`-f` 指定字段，`1,3`、`2-5`、`3-` 都支持。
- 字段里含分隔符的真 CSV 别用 cut，老老实实上 Python csv 或 awk 的 FPAT。
- cut 不会合并连续分隔符；空格对齐的输出更适合用 awk（默认按空白切且自动合并）。
