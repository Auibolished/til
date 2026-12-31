# SQL：CASE WHEN，查询里写条件分支

```sql
-- 按分数打等级
SELECT name, score,
  CASE
    WHEN score >= 90 THEN '优秀'
    WHEN score >= 60 THEN '及格'
    ELSE '不及格'
  END AS level
FROM students;

-- 简单形式：等值判断
SELECT name,
  CASE status
    WHEN 1 THEN '启用'
    WHEN 0 THEN '停用'
    ELSE '未知'
  END AS status_text
FROM users;
```

- `CASE` 按顺序匹配，第一个满足的分支就返回，后面的不再看。
- 没写 `ELSE` 又都没匹配上，返回 NULL。
- 聚合里也能用：`SUM(CASE WHEN status=1 THEN 1 ELSE 0 END)` 就是条件计数。
