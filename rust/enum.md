# Rust：enum 基础

```rust
enum Status {
    Ok,
    NotFound,
    Error(String),
}

fn handle(s: Status) {
    match s {
        Status::Ok => println!("ok"),
        Status::NotFound => println!("404"),
        Status::Error(msg) => println!("error: {}", msg),
    }
}
```

- 枚举的变体可以带数据，`Error(String)` 就是带了一个字符串。
- `match` 必须穷尽所有变体，少写一个编译不过。
- 比起用字符串或数字表示状态，枚举让编译器帮你把关。
