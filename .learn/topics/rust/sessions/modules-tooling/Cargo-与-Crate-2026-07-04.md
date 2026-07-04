# Cargo 与 Crate — Learning Session

> **Date:** 2026-07-04
> **Topic:** Rust
> **Path:** 模块与工程化 → Cargo 与 Crate
> **Level:** intermediate（已掌握模块系统、特质、泛型）

---

## Positioning

Cargo 是 Rust 的官方构建系统 + 包管理器，类似 npm/yarn。它管理依赖、编译、测试、文档、发布。学完它你就具备完整的项目工具链知识，能写真实项目。位于「模块与工程化」领域，是上一节模块系统的搭档（模块管"代码怎么分"，Cargo 管"项目怎么构建和依赖"）。

## Core Mechanism

### 1. Package vs Crate vs Module（三层，易混）

| 层级 | 含义 | 类比 |
|------|------|------|
| **Package** | 一个 `Cargo.toml` 描述的包 | npm package |
| **Crate** | 编译单元（bin 或 lib），一个 package 可含多个 | 一个构建产物 |
| **Module** | crate 内代码分组（上一节） | crate 内部结构 |

- 一个 package **默认含 1 个 crate**：有 `src/main.rs` 就是 bin，有 `src/lib.rs` 就是 lib。
- 一个 package 可**同时**有 bin 和 lib，或多个 bin（`src/bin/*.rs` 每个文件一个 bin crate）。
- 简记：**Package ≥ Crate > Module**。

### 2. `Cargo.toml` 结构（≈ package.json）

```toml
[package]                              # 包元信息
name = "myapp"
version = "0.1.0"
edition = "2021"                       # Rust edition（语言特性集）

[dependencies]                         # 生产依赖（≈ dependencies）
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1", features = ["full"] }

[dev-dependencies]                     # 仅测试/bench 用（≈ devDependencies）
pretty_assertions = "1"

[[bin]]                                # 多 bin 时显式声明
name = "myapp"
path = "src/main.rs"

[features]                             # 条件编译特性（见第 6 点）
default = ["json"]
json = ["serde"]
```

### 3. 常用命令（≈ npm scripts，但内置）

| 命令 | 作用 | 开发场景 |
|------|------|---------|
| `cargo new myapp` | 创建二进制项目 | 新项目 |
| `cargo new mylib --lib` | 创建库项目 | 新库 |
| `cargo init` | 在当前目录初始化 | 已有代码 |
| `cargo check` | **只做类型检查，不生成代码**（比 build 快很多） | **开发时最常用** |
| `cargo build` | 编译 | 生成可执行 |
| `cargo build --release` | 开启优化编译 | 发布/基准 |
| `cargo run` | 编译并运行 | 跑程序 |
| `cargo test` | 运行测试 | 测试 |
| `cargo fmt` | 格式化代码 | 提交前 |
| `cargo clippy` | **lint（约 200+ 条建议）** | 提交前 |
| `cargo doc --open` | 生成文档并打开 | 看文档 |
| `cargo add serde` | 添加依赖（写入 Cargo.toml） | 加依赖 |
| `cargo update` | 升级依赖（在 SemVer 范围内） | 更新 |
| `cargo tree` | 打印依赖树 | 排查冲突 |

**最常用三连**：`cargo check`（写代码时反复）、`cargo test`、`cargo clippy`。

### 4. 依赖版本语法（SemVer，≈ npm）

```toml
serde = "1.0"              # 默认 ^：兼容更新 >=1.0.0, <2.0.0（≈ npm 的 ^）
serde = "=1.0.185"         # = 精确版本
serde = "~1.0"             # ~ 补丁更新 >=1.0.0, <1.1.0
serde = ">=1.0, <2.0"      # 范围
serde = "*"                # 任意（别用）
```
默认的 `"1.0"` 等价 `^1.0`（语义化兼容），和 npm 的 `^` 一致。

### 5. 依赖来源

```toml
# crates.io（默认）
serde = "1.0"

# git 仓库
mylib = { git = "https://github.com/user/mylib", branch = "dev" }
# 也可 tag = "v1.0", rev = "abc123"

# 本地路径（monorepo/开发本地库）
mylib = { path = "../mylib" }

# 可选依赖（配合 features）
serde = { version = "1.0", optional = true }
```

### 6. features（条件编译，重要）

```toml
[features]
default = ["json"]            # 默认启用的 feature
json = ["dep:serde"]          # json feature 启用 serde 依赖
advanced = []

[dependencies]
serde = { version = "1.0", optional = true }   # 可选依赖
```
- 用法：`cargo build --features "advanced"` 或作为依赖时 `mylib = { version = "1", features = ["advanced"] }`。
- 代码里：`#[cfg(feature = "json")] mod json;` 条件编译。
- 常见：`tokio` 的 `["full"]`/`["rt", "macros"]`、`serde` 的 `["derive"]`。

### 7. workspace（monorepo，≈ npm workspaces）

```toml
# 根 Cargo.toml
[workspace]
members = ["lib1", "lib2", "app"]
resolver = "2"
```
- 多个 package 共享同一个 `Cargo.lock`、`target/` 目录、依赖版本。
- 成员间互相依赖用 `path =`。
- 类似 lerna/npm workspaces。

### 8. `Cargo.lock`（≈ package-lock.json）

- **应用（bin）**：**提交** Cargo.lock 到 git（保证可复现构建）。
- **库（lib）**：通常**不提交**（让下游应用决定锁文件）。
- 这是和 npm 的细微差别：npm 通常都提交 lock，Rust 库约定不提交。

## Analogy（高度类比 npm，这是最亲切的对应）

| Rust | npm/Node |
|------|----------|
| `Cargo.toml` | `package.json` |
| `Cargo.lock` | `package-lock.json` |
| `crates.io` | npm registry |
| `cargo build/run/test` | `npm run build/start/test` |
| `[dependencies]` / `[dev-dependencies]` | `dependencies` / `devDependencies` |
| `cargo add serde` | `npm install serde` |
| `cargo update` | `npm update` |
| workspace | npm workspaces / lerna |
| features | 无直接对应（最接近：可选依赖 + 条件编译） |
| edition（2021） | 无（语言标准版本） |

**类比不覆盖（差异）：**
1. Cargo 是**单体工具**（构建+依赖+测试+文档+发布全包），npm 生态分散（需 webpack/eslint/jest 等）。
2. Cargo **强制锁文件策略**（库不提交 lock），npm 较灵活。
3. `cargo check` 比 `tsc --noEmit` 还快（增量编译，开发体验极佳）。
4. `cargo clippy` 是官方内置的强 lint，比 eslint 更"内卷"地推荐地道写法。
5. crates.io 发布前必须经过 `cargo publish`（中心化但只读，不可删除版本），npm 可 `unpublish`。

## Code Example

**创建并运行一个项目：**
```bash
cargo new myapp && cd myapp
# 生成：myapp/Cargo.toml + src/main.rs + .git + .gitignore

cargo add serde --features derive     # 加依赖（写入 Cargo.toml）
cargo add tokio --features full

cargo check    # 写代码时反复用（快）
cargo run      # 跑起来
cargo test     # 测试
cargo clippy   # lint
cargo fmt      # 格式化
cargo build --release  # 发布构建（优化，慢但产物快）
```

**完整 `Cargo.toml`（带 features + workspace 示意）：**
```toml
[package]
name = "myapp"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1", features = ["rt-multi-thread", "macros"] }
log = "0.4"

[features]
default = []
debug-mode = []            # cargo build --features debug-mode

[profile.release]          # release 优化配置
lto = true                 # 链接时优化
codegen-units = 1          # 单单元编译（更慢但更优）
```

**多 crate workspace 结构：**
```
myrepo/
├── Cargo.toml          # [workspace] members = ["core", "cli"]
├── core/               # 库 crate
│   ├── Cargo.toml
│   └── src/lib.rs
└── cli/                # bin crate，依赖 core
    ├── Cargo.toml      # core = { path = "../core" }
    └── src/main.rs
```

**代码里用 features 条件编译：**
```rust
#[cfg(feature = "debug-mode")]
fn debug_log(msg: &str) { println!("[debug] {msg}"); }

#[cfg(not(feature = "debug-mode"))]
fn debug_log(_msg: &str) {}
```

## Common Misconceptions

1. **开发时用 `cargo build` 而非 `cargo check`**：`check` 不生成代码，快很多，写代码时反复用 `check`，要运行才 `build`/`run`。
2. **库项目提交 `Cargo.lock`**：库应让下游决定锁文件，约定不提交（与应用相反）。
3. **混淆 package 和 crate**：package 是 Cargo.toml 描述的包；crate 是编译单元。一个 package 可含多个 crate（多 bin、或 bin+lib）。
4. **不熟悉 features 被库的 feature 卡住**：很多 crate 默认 feature 不全（如 tokio 默认不带宏），要 `features = ["macros"]`。看报错"feature not enabled"时查文档加 feature。
5. **以为 `cargo build` 会自动跑测试**：不会，测试要 `cargo test`。
6. **忽视 `cargo clippy`**：clippy 是地道 Rust 写法的最佳老师，它会教你用更优的 API（如 `if let` 替代 `match` 单分支）。新手应常开。
7. **依赖路径 `path` 用绝对路径**：用相对路径（`path = "../core"`），保证项目可移植。

## Socratic Check

1. `cargo check` 和 `cargo build` 的区别是什么？为什么开发时应该多用 check？
2. 你写了一个发布到 crates.io 的库，应该把 `Cargo.lock` 提交到 git 吗？为什么和应用相反？
3. 用 `tokio` 时报错"macro `main` not found"，最可能的原因是什么？（提示：features）

---

## Quick Summary
- **三层**：Package（Cargo.toml）≥ Crate（编译单元）> Module（代码分组）。
- `Cargo.toml` ≈ package.json：`[package]`/`[dependencies]`/`[dev-dependencies]`/`[features]`/`[[bin]]`。
- **常用命令**：`check`（开发反复用，快）、`run`/`build`/`test`/`fmt`/`clippy`/`doc`/`add`。
- 依赖版本默认 `^`（兼容更新）；来源：crates.io / git / path / optional。
- **features** 做条件编译和可选依赖，代码用 `#[cfg(feature = "...")]`。
- **workspace** 管 monorepo；库不提交 Cargo.lock，应用提交。
- 相比 npm：Cargo 是单体工具（构建+依赖+测试+文档+发布）、`check` 极快、`clippy` 是地道写法导师、crates.io 版本不可删。

## Next Steps
(Will be updated after the user chooses a sub-topic direction)
