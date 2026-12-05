# TS：interface 和 type 到底用哪个

```ts
// interface：对象结构，支持"声明合并"
interface User {
  id: number;
  name: string;
}
interface User {
  email?: string;  // 合并进同一个 User
}

// type：别名，能表达联合、元组这些 interface 写不了的
type ID = string | number;
type Point = [number, number];
type Status = "ok" | "fail";
```

- 描述对象/类的形状：用 `interface`，语义清楚，还能被 `implements`。
- 需要联合类型、元组、映射类型：只能用 `type`。
- 第三方库的类型扩展（声明合并）必须用 `interface`。
- 团队里统一一种就行，别混着用，review 时少吵架。
