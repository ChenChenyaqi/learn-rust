# Option 与 Result — Learning Session

> **Date:** 2026-07-04
> **Topic:** Rust
> **Path:** 错误处理 → Option 与 Result
> **Level:** intermediate（已掌握枚举、模式匹配）

---

## Positioning

Rust **没有 `null`，也没有 `try/catch`**（准确说：默认没有，`catch_unwind` 是逃生舱）。"值可能缺失"和"操作可能失败"都用**类型**来表达——`Option<T>` 表示"可能有值也可能没有"，`Result<T, E>` 表示"可能成功也可能失败"。它位于错误处理领域，是你写任何真实 Rust 代码绕不开的两个枚举。

## Core Mechanism

### 1. Option<T> —— 表达"缺失"

`Option` 就是一个标准库提供的两变体枚举：

```rust
enum Option<T> {
    Some(T),
    None,
}
```

- 有值 → `Some(值)`；没有 → `None`。
- 它**不是 null**。`None` 是一个**有类型的值**（`Option<T>` 类型），编译器清楚地区分"`T`"和"`Option<T>`"，你**无法**把 `Option<T>` 当 `T` 直接用。
- 想取出内部 `T`，必须**显式处理 None**（用 `match`/`if let`/`unwrap` 等）。这是 Rust 强制处理缺失的根源。

### 2. Result<T, E> —— 表达"可恢复的失败"

```rust
enum Result<T, E> {
    Ok(T),   // 成功的值
    Err(E),  // 错误值（类型由你定）
}
```

- `Result` 把"错误"变成**普通值**，参与类型系统、被 `return`、被组合、被转换。
- `E` 是错误类型，你可以用任何类型（通常是实现 `std::error::Error` 的自定义类型）。

### 3. Option vs Result 的语义边界（重要）

| | Option | Result |
|---|--------|--------|
| 语义 | "有 / 没有"（缺失是**预期**的正常情况） | "成功 / 失败"（失败是**异常**情况，需要解释原因） |
| 例 | `HashMap.get(key)` —— key 不存在不是"错误" | `str.parse::<i32>()` —— 解析失败是个有原因的错误 |
| None 携带信息 | 无 | `Err(E)` 携带错误细节 |

**判断标准**：缺失是否"需要解释原因"？不需要 → `Option`；需要 → `Result`。

### 4. panic! —— 不可恢复错误（与 Result 对立）

- `panic!` 是**程序无法继续运行**时的终止机制：展开栈（或直接 abort），通常意味着 bug 或不变量被破坏。
- 触发 panic 的常见方式：`panic!` 宏、`unwrap()`/`expect()` 遇到 `None`/`Err`、数组越界、`assert` 失败、整数溢出（debug 模式）。
- **原则**：可恢复的错误用 `Result`（让调用者决定怎么处理）；真正不可恢复的才用 `panic!`。生产代码应尽量少 `unwrap`。

### 5. 常用方法（combinator 风格，类比函数式编程）

`Option` 和 `Result` 都内置大量方法，避免到处写 `match`：

**Option<T>：**
| 方法 | 作用 |
|------|------|
| `unwrap()` | 取值；`None` 时 **panic** |
| `expect(msg)` | 取值；`None` 时 panic 并带消息 |
| `unwrap_or(d)` | 取值；`None` 时返回默认值 `d` |
| `unwrap_or_else(\|\| f())` | 取值；`None` 时调用闭包产生默认值 |
| `map(f)` | `Some(x)` → `Some(f(x))`；`None` → `None` |
| `and_then(f)` | 类似 `map` 但 `f` 返回 `Option`（flat map，避免 `Option<Option<_>>`） |
| `or(opt)` | `None` 时用备选 `opt` |
| `is_some()` / `is_none()` | 判断（尽量少用，优先用 `match`/`if let`） |
| `take()` | 取出值，原位置变 `None` |

**Result<T, E>：** 有对应方法，外加 `map_err(f)`（转换错误类型）、`ok()` → `Option<T>`、`err()` → `Option<E>`。

## Analogy（类比 TS，注意局限）

**Option<T> ≈ TS 的 `T | null | undefined`，但带强制处理：**
- TS：`function find(key: string): string | undefined` —— 调用方**可以**忘记检查 `undefined` 直接用，运行时崩。
- Rust：`fn find(key: &str) -> Option<String>` —— 调用方**必须**从 `Option` 里取出 `String`，无法绕过，编译期保证。

**Result<T, E> ≈ TS 里的 "typed Result 模式"（同步版的 Promise reject）：**
- 最接近的 TS 写法：`type Result<T,E> = { ok: true; value: T } | { ok: false; error: E }`（如 `neverthrow` 库）。
- 与 Promise 的区别：Promise 是**异步**且错误会"自动冒泡"；`Result` 是**同步的普通值**，必须显式传播（下节的 `?` 运算符就是为此而生）。

**类比不覆盖：**
1. TS 的 `try/catch` 捕获的异常是 `unknown`/`any`，类型不安全；Rust 的 `Result` 错误类型 `E` 完全类型化。
2. TS 的 null 是**运行时**的坑，Rust 的 Option 是**编译时**的保证。
3. Rust 没有 `throw`，函数签名必须声明 `Result` 才能返回错误——错误**出现在类型签名里**，调用者一眼可见（TS 的 `throws` 只是文档，不进类型）。

## Code Example

```rust
// ① Option：从 HashMap 查找
use std::collections::HashMap;

fn greet(map: &HashMap<&str, i32>, name: &str) -> String {
    match map.get(name) {           // get 返回 Option<&i32>
        Some(age) => format!("你好 {name}，你 {age} 岁"),
        None      => format!("不认识 {name}"),  // 强制处理
    }
}

// ② Result：解析数字
fn double(input: &str) -> Result<i32, String> {
    // parse 失败返回 Err(std::num::ParseIntError)，这里先不展开错误类型转换
    let n: i32 = input.parse().map_err(|e| format!("解析失败: {e}"))?;
    //                          ^^^^^^^^ 把 ParseIntError 转成 String
    //                          ^ ? 会在下一节深入，这里先把 Err 往上传
    Ok(n * 2)
}

// ③ 用 combinator 避免写 match
fn first_word_len(s: Option<&str>) -> usize {
    s.map(|w| w.len())        // Some("hi") -> Some(2)；None -> None
     .unwrap_or(0)            // 取出，没有就返回 0
}

// ④ 链式处理（and_then = flat map）
fn parse_and_double(input: &str) -> Option<i32> {
    input.parse::<i32>().ok()   // Result -> Option（丢弃错误原因）
        .and_then(|n| if n > 0 { Some(n * 2) } else { None })
}

fn main() {
    let mut ages = HashMap::new();
    ages.insert("alice", 30);
    println!("{}", greet(&ages, "alice")); // 你好 alice，你 30 岁
    println!("{}", greet(&ages, "bob"));   // 不认识 bob

    // unwrap：原型/测试里方便，生产代码慎用（可能 panic）
    let x: i32 = "42".parse().unwrap();    // 没问题
    // let y: i32 = "abc".parse().unwrap(); // 运行时 panic！

    println!("{:?}", first_word_len(Some("hello"))); // 5
    println!("{:?}", first_word_len(None));          // 0
}
```

**关键点**：
- `HashMap::get` 返回 `Option<&V>`——key 不存在是正常情况，不是错误，所以用 `Option` 而非 `Result`。
- `str::parse` 返回 `Result`——解析失败需要原因（`ParseIntError`），所以用 `Result`。
- `map`/`and_then`/`unwrap_or` 让你像写 `Promise.then` 链一样处理 `Option`，避免重复的 `match`。
- `unwrap()` 是"我相信这里不会失败，失败了就 panic"——适合原型和测试，生产代码用 `?` 或显式 `match`。

## Common Misconceptions

1. **滥用 `unwrap()`**：生产代码里到处 `unwrap` 等于把"可恢复错误"降级成"panic 崩溃"。原型/测试可以，正式代码用 `?` 或显式处理。
2. **把 Option 当 Result 用**（或反之）：缺失用 `Option`，失败用 `Result`。给 `Option` 加错误原因就升级成 `Result`；给 `Result` 丢弃错误（`.ok()`）就降级成 `Option`。
3. **以为 `None`/`Err` 像 null 那样"传染"**：它们是普通值，必须显式处理才会"取出"内部值；不处理就一直是 `Option`/`Result` 类型，无法当 `T` 用。
4. **`is_some()`/`is_ok()` 然后手动 `unwrap`**：这是把 Rust 降级回 TS 的 null 检查。优先用 `match`/`if let`/`map` 等，让类型系统帮你保证穷尽。
5. **错误类型 `E` 随便选**：早期可以用 `String`，但项目变大后应定义实现 `Error` 的自定义类型（下下节"自定义错误"会讲）。

## Socratic Check

1. `HashMap::get` 为什么返回 `Option<&V>` 而不是 `Result<&V, SomeError>`？（提示：key 不存在算"失败"吗？）
2. `s.map(|w| w.len()).unwrap_or(0)` 和下面用 `match` 的写法等价吗？为什么 `map` 更受欢迎？
   ```rust
   match s { Some(w) => w.len(), None => 0 }
   ```
3. 如果一个函数要返回"可能解析失败的数字"，用 `Option<i32>` 还是 `Result<i32, ParseIntError>`？为什么？

---

## Quick Summary
- Rust 没 `null`/`try-catch`：缺失用 `Option<T>`（`Some`/`None`），可恢复失败用 `Result<T, E>`（`Ok`/`Err`），不可恢复才 `panic!`。
- `Option`/`Result` 是**普通枚举值**，必须显式处理才能取出内部 `T`——编译期保证，绕不过去。
- 语义边界：缺失（无需原因）→ `Option`；失败（需原因）→ `Result`。
- 用 `match`/`if let`/`map`/`and_then`/`unwrap_or` 处理；`unwrap`/`expect` 会 panic，原型/测试用。
- 相比 TS：Option 比 `T | null` 多了**强制处理**；Result 比 `try/catch` 多了**类型化错误**；错误进**函数签名**。

## Next Steps
(Will be updated after the user chooses a sub-topic direction)
