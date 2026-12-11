# Git：pull，拉取远程更新的两种姿势

```bash
# 最常用：拉取并合并到当前分支
git pull

# 等价于先 fetch 再 merge
git fetch origin
git merge origin/main

# 拉取并变基：历史保持一条直线
git pull --rebase

# 拉取指定分支
git pull origin dev
```

- `git pull` = `fetch` + `merge`，有冲突时要手动解决再提交。
- 团队协作推荐 `pull --rebase`，历史干净，少一堆 merge 提交。
- 拉之前先 `git status` 确认工作区干净，不然容易把改动搅在一起。
