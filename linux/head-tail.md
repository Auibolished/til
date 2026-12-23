# Linux：head/tail，看文件头尾

```bash
# 看前 10 行（默认就是 10 行）
head file.txt
head -n 5 file.txt   # 前 5 行

# 看末尾 10 行
tail file.txt
tail -n 20 app.log   # 末尾 20 行

# 实时追踪日志：新写进来的行立刻显示
tail -f app.log

# 追踪并显示最后 50 行再继续跟
tail -n 50 -f app.log
```

- `tail -f` 是看日志的标配，退出按 Ctrl+C。
- 日志文件被轮转（改名重建）后，`-f` 跟丢，改用 `-F`。
- 只想看中间一段用 `sed -n '10,20p'`。
