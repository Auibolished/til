# Linux：paste，把文件按列拼起来

```bash
cat names.txt   # alice / bob / carol（每行一个）
cat scores.txt  # 90 / 85 / 95
paste names.txt scores.txt
# alice   90
# bob     85
# carol   95

paste -d ',' names.txt scores.txt   # 用逗号分隔，拼 CSV
paste -s names.txt                  # 把一个文件的多行拼成一行
seq 1 6 | paste - - -               # 三列排版：1 2 3 / 4 5 6
```

- 默认分隔符是 Tab，`-d` 可以换任意字符。
- `paste - -` 是把标准输入当两个文件交替读，排多列的小技巧。
- 两文件行数不一致时，缺的行留空。
