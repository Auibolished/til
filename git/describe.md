# Git：describe，给当前提交一个可读版本号

```bash
git tag v1.2.0
# 之后又提交了 3 次
git describe --tags
# v1.2.0-3-g1a2b3c4  （最近标签-之后提交数-g短哈希）

git describe --tags --always   # 没标签时退回短哈希，不报错
git describe --tags --abbrev=0 # 只输出最近的标签名
```

- 构建时把 describe 输出嵌进版本号，一眼知道基于哪个发布版、多了几个提交。
- 正好在标签上时只输出标签名本身。
- `--dirty` 还能标出工作区有未提交修改。
