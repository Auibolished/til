# Git：amend，刚提交就想改

```bash
# 忘加文件了
git add 漏掉的文件
git commit --amend --no-edit   # 并进上一个提交，不改 message

# 写错提交信息了
git commit --amend -m "正确的 message"
```

- `amend` 是改写历史，会产生新的 hash，只对**还没 push** 的提交用。
- 已经 push 的提交 amend 后要 `git push --force-with-lease`，
  比 `--force` 安全（远端有人先推了会拒绝）。
- 提交信息写错别字、漏加文件，这两个场景用 amend 最多。
