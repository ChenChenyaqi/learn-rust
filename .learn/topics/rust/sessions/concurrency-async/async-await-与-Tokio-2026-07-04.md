# async/await 与 Tokio — Learning Session

> **Date:** 2026-07-04
> **Topic:** Rust
> **Path:** 并发与异步 → async/await 与 Tokio
> **Level:** intermediate（已掌握线程、闭包/move、特质）
> **Docs verified:** tokio `/tokio-rs/tokio`（Context7）

---

## Positioning

async/await 是 Rust 处理**高并发 I/O**的现代方式（网络服务、文件、定时器）。它是并发领域的第三块，和你已学的线程互补——线程适合 CPU 密集，async 适合大量 I/O 并发。**语法和 TS 几乎一样**，但底层有三个本质差异。需要 Tokio 这样的 runtime 驱动。

## Core Mechanism

### 1. `async fn` 与 `.await`（语法和 TS 一致）

```rust
async fn fetch_data(id: u32) -> String {   // async fn 返回 Future
    // ...异步操作...
    format!("data-{id}")
}

async fn run() {
    let s = fetch_data(42).await;           // .await 等待 Future 完成
    println!("{s}");
}
```
- `async fn` 的返回类型是 `impl Future<Output = T>`（不直接是 `T`）。
- `.await` 暂停当前 task 直到 Future 完成，期间可让出执行权给其他 task。

### 2. 🔥 差异一：Future 是惰性的（最重要！）

这是和 TS `Promise` 最大的区别：
```rust
let fut = fetch_data(42);   // ← 此时**什么都没发生**！函数体没执行
fut.await;                   // ← 这里才开始执行
```
- Rust 的 Future 是**惰性**的（lazy）：创建时不执行，必须 `.await` 或被 `spawn` 才会运行。
- TS 的 Promise 是**急切**的（eager）：`fetchData()` 调用瞬间就开始执行。
- **类比**：Rust Future 像"描述了一份待办工作"，要你按下"开始"（await）才动；TS Promise 像已经开始的工作，你只是等它完成。

### 3. 🔥 差异二：需要 runtime（executor）

Rust **标准库不提供 async runtime**——`async fn` 本身不会自动跑。你需要一个 **executor（执行器）** 来 poll Future，最流行的是 **Tokio**：
```rust
#[tokio::main]              // 这个宏创建 Tokio runtime 并驱动 async main
async fn main() {
    fetch_data(42).await;   // 在 runtime 里才能 await
}
```
- TS 自带事件循环（V8/浏览器），`async` 自动跑。
- Rust 把 runtime 做**可选、可替换**的设计（Tokio/async-std/smol），更灵活但要选一个。

### 4. 🔥 差异三：零成本（编译成状态机）

Rust 的 `async fn` 在编译时被**改写成一个状态机**（每个 `.await` 是一个状态切换点），不分配堆上的 Promise 对象。这是 Rust async 性能高的根源——和手写回调一样快，却有 async/await 的可读性。

### 5. Tokio 核心 API（已用 Context7 核对）

**入口：**
```rust
#[tokio::main]
async fn main() { /* ... */ }     // 默认多线程 runtime
```

**spawn task（轻量并发，相当于"绿色线程"）：**
```rust
let handle = tokio::spawn(async {
    42                             // task 返回值
});
let result = handle.await.unwrap(); // 等待 task（i32, 异步 JoinHandle）
```
- `tokio::spawn` 要求 Future 是 **`Send + 'static`**（和线程 `move` 闭包同理——task 可能跨工作线程调度，必须拥有数据且能跨线程）。
- **task 比 OS 线程轻量得多**（M:N 调度，一个线程跑成千上万 task），适合高并发 I/O。

**并发等待多个：**
```rust
let (r1, r2) = tokio::join!(future1, future2);  // 并发跑两个，都完成才返回
```

**多路复用（select!）：**
```rust
tokio::select! {
    val = receiver.recv() => println!("收到 {val:?}"),
    _ = tokio::time::sleep(Duration::from_secs(1)) => println!("超时"),
}   // 哪个先完成用哪个，其余取消
```

### 6. task vs thread（什么时候用哪个）

| | OS 线程 (`std::thread`) | async task (`tokio::spawn`) |
|---|------------------------|------------------------------|
| 开销 | 大（MB 级栈） | 小（KB 级，可开成千上万） |
| 适合 | CPU 密集计算 | I/O 密集（网络/文件/定时器） |
| 调度 | OS 抢占式 | runtime 协作式（.await 让出） |
| 通信 | `mpsc` channel | `tokio::sync` channel |

### 7. async 时代的同步原语（Tokio 自带）

Tokio 提供 async 版：`tokio::sync::Mutex`、`tokio::sync::mpsc`、`tokio::sync::oneshot`、`tokio::sync::RwLock`。和标准库的区别：await 锁时不阻塞线程（让出给其他 task）。

## Analogy（高度类比 TS async/await，但三个关键差异）

**语法几乎一样：**
```rust
// Rust
async fn fetch() -> String { ... }
async fn main() { let s = fetch().await; }
```
```ts
// TS
async function fetch(): Promise<string> { ... }
async function main() { const s = await fetch(); }
```

**三个本质差异：**

| | Rust async | TS async |
|---|-----------|----------|
| 执行时机 | **惰性**（Future 不 await 不跑） | **急切**（调用即执行） |
| 运行时 | **需自选 runtime**（Tokio 等） | **内置事件循环** |
| 实现 | **零成本状态机**（无 Promise 对象） | 基于 Promise 对象 |

**类比不覆盖（重要）：**
1. TS 调用 async function 立即得到一个"已开始"的 Promise；Rust 调用 async fn 得到一个"待启动"的 Future，忘记 await 就**完全不执行**（编译器会警告 unused）。
2. TS 无需关心 executor；Rust 必须用 `#[tokio::main]` 或手动建 runtime，否则 `await` 无法执行。
3. Rust 的 `tokio::spawn` 要求 `Send + 'static`（跨线程 task）；TS 的 async 没有这个约束（单线程）。
4. Rust async 函数里**不能**直接调用同步阻塞 API（会卡住整个线程），要用 async 版（如 `tokio::fs`、`tokio::time::sleep`）；TS 同步阻塞同样卡事件循环，但库生态已 async 化。

## Code Example

**`Cargo.toml`：**
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }   # full 开启所有特性（简化）
```

**代码：**
```rust
use tokio::time::{sleep, Duration};

// ① async fn：返回 Future，惰性
async fn fetch_data(id: u32) -> String {
    sleep(Duration::from_millis(100)).await;   // 模拟异步 I/O
    format!("data-{id}")
}

#[tokio::main]                                   // ② Tokio runtime 入口
async fn main() {
    // ③ 串行 await（顺序执行）
    let a = fetch_data(1).await;
    let b = fetch_data(2).await;
    println!("串行: {a}, {b}");                  // 约 200ms

    // ④ 并发：tokio::join! 同时跑，总时长约 100ms（而非 200ms）
    let (a, b) = tokio::join!(fetch_data(1), fetch_data(2));
    println!("并发: {a}, {b}");

    // ⑤ spawn task：后台并发（轻量，可开大量）
    let mut handles = vec![];
    for i in 0..3 {
        handles.push(tokio::spawn(async move {   // move：捕获 i，要求 Send + 'static
            fetch_data(i).await
        }));
    }
    for h in handles {
        println!("task 结果: {}", h.await.unwrap());
    }

    // ⑥ 惰性验证：创建 Future 不 await 就不执行
    let _unused = fetch_data(99);                // ← 此时 fetch_data 体没执行
    // 没有 .await，函数体永远不会跑

    // ⑦ select! 多路复用（超时控制）
    tokio::select! {
        val = fetch_data(7) => println!("完成: {val}"),
        _ = sleep(Duration::from_millis(50)) => println!("超时！"),
    }
}
```

**逐段说明：**
- ③ 两个串行 await 共约 200ms；④ `tokio::join!` 并发，约 100ms——这是 async 的核心价值。
- ⑤ `tokio::spawn` 后台跑 task，每个 task 是独立的 Future；`handles.push` 收集 `JoinHandle`，再逐个 await。
- ⑥ `_unused = fetch_data(99)` 是惰性的——没 await 就不执行（编译器会警告 unused Future）。
- ⑦ `select!` 哪个分支先完成就用哪个，常用于超时控制。

## Common Misconceptions

1. **调用 async fn 就开始执行**：❌ Rust Future **惰性**，必须 `.await` 或 `spawn` 才跑。忘记 await 是常见 bug（编译器警告）。
2. **以为 async 会自动运行**：❌ Rust **标准库无 runtime**，必须用 `#[tokio::main]` 或建 runtime，否则 await 无法执行。
3. **在 async 里调用同步阻塞 API**：如 `std::thread::sleep` 或 `std::fs::read`——会**卡住整个工作线程**（连带它上面的其他 task）。要用 async 版（`tokio::time::sleep`、`tokio::fs`）。
4. **以为 await 会阻塞线程**：`.await` 是**让出**（yield）给其他 task，不是阻塞——线程继续干别的活，这是高并发的根源。
5. **混淆串行 await 和并发**：`a.await; b.await;` 是串行；`tokio::join!(a, b)` 才是并发。前者总时长相加，后者取最大。
6. **`tokio::spawn` 忘了 `Send + 'static`**：task 可能跨线程调度，捕获的数据必须能跨线程且拥有。借用局部变量会报错，用 `move`。
7. **用 OS 线程处理高并发 I/O**：每个连接开一个线程开销太大。高并发 I/O 用 async task。

## Socratic Check

1. `let fut = fetch_data(1);`（不 await）之后，`fetch_data` 的函数体执行了吗？和 TS 的 `const p = fetchData();` 有何本质区别？
2. 为什么 Rust 必须用 `#[tokio::main]`，而 TS 的 `async function main()` 直接就能跑？
3. `a.await; b.await;` 和 `tokio::join!(a, b)` 在总耗时上有什么区别？为什么？

---

## Quick Summary
- `async fn` 返回 `Future<Output=T>`，`.await` 等待完成。语法和 TS 一致。
- **三个本质差异**：① Future **惰性**（不 await 不跑）vs Promise 急切；② 需 **runtime**（Tokio）vs 内置事件循环；③ **零成本状态机** vs Promise 对象。
- Tokio 核心：`#[tokio::main]`（入口）、`tokio::spawn`（task，需 `Send + 'static`）、`tokio::join!`（并发等待）、`tokio::select!`（多路复用）。
- **task 比 OS 线程轻量**，适合高并发 I/O；CPU 密集用线程。
- async 里**不能阻塞**：用 async 版 API（`tokio::fs`/`tokio::time`），否则卡整个线程。
- `.await` 是让出（yield）不是阻塞——这是高并发的根源。
- 相比 TS：惰性、需 runtime、零成本；调用 async fn 不立即执行。

## Next Steps
(Will be updated after the user chooses a sub-topic direction)
