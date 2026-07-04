# rust

> 6/30 mastered · 20% complete

## 语言基础

- 🟢 **变量与可变性** (mastered)
  - let / let mut / const / static
  - shadowing 遮蔽
- 🔵 **原始类型与字面量** (in progress)
  - 整数 i32/u64/isize、浮点 f64、bool、char
  - 元组与数组
  - 类型后缀字面量 10i32
- 🔵 **控制流** (in progress)
  - if/else 是表达式
  - loop/while/for
  - break 带返回值
- 🟢 **函数** (mastered)
  - fn 定义、参数与返回值
  - 语句 vs 表达式
- 🔵 **字符串与切片** (in progress)
  - String vs &str
  - UTF-8 编码与字节/字符
  - 切片 &[T] 与范围语法

## 所有权系统

- 🟢 **所有权与移动语义** (mastered)
  - 所有权规则
  - 移动语义 Move (Copy trait 的例外)
  - Clone 与深拷贝
- 🟢 **引用与借用** (mastered)
  - 不可变引用 &T 与可变引用 &mut T
  - 借用规则（一个可变 OR 多个不可变）
  - NLL 非词法生命周期
- 🔵 **生命周期** (in progress)
  - 显式生命周期参数 'a
  - 生命周期省略规则
  - 'static 与生命周期约束
- 🔵 **智能指针** (in progress)
  - Box<T> 堆分配
  - Rc<T> / Arc<T> 引用计数共享
  - RefCell<T> / Mutex 内部可变性

## 数据结构与模式匹配

- 🟢 **结构体** (mastered)
  - 命名字段结构体 / 元组结构体 / 单元结构体
  - 更新语法 ..
  - 派生 Debug/Clone
- 🟢 **枚举** (mastered)
  - 代数数据类型 ADT
  - Option<T> 与 null 安全
  - 带数据的枚举变体
- 🔵 **模式匹配** (in progress)
  - match 穷尽性
  - if let / while let / let-else
  - 解构与绑定 @ / ..=
- 🔵 **方法与关联函数** (in progress)
  - impl 块、self/&self/&mut self
  - 关联函数（类似静态方法）
  - 运算符重载 via traits
- 🔵 **集合** (in progress)
  - Vec<T> 动态数组
  - HashMap<K,V> / BTreeMap
  - VecDeque / LinkedList 等

## 特质与泛型

- 🔵 **特质 Traits** (in progress)
  - trait 定义与实现（类比 TS interface）
  - 默认方法
  - 常见 trait: Display/Debug/Clone/From
- 🔵 **泛型与特质约束** (in progress)
  - 泛型函数/结构体 <T>
  - trait bound: <T: Trait>
  - impl Trait 语法、where 子句
- 🔵 **特质对象与分发** (in progress)
  - dyn Trait 动态分发（类比联合类型）
  - 静态分发 vs 动态分发
  - 对象安全 trait

## 错误处理

- 🔵 **Option 与 Result** (in progress)
  - Option<T> 处理缺失值
  - Result<T, E> 处理可恢复错误
  - panic! 不可恢复错误
- 🔵 **? 运算符与错误传播** (in progress)
  - ? 提前返回错误
  - From trait 自动转换错误类型
  - unwrap / expect / unwrap\_or
- 🔵 **自定义错误** (in progress)
  - 实现 Error trait
  - thiserror 派生库
  - anyhow 应用层错误聚合

## 函数式特性

- 🔵 **闭包** (in progress)
  - 闭包语法 |x| {}
  - 捕获方式 Fn/FnMut/FnOnce
  - move 闭包
- 🔵 **迭代器** (in progress)
  - Iterator trait 与 next
  - 适配器 map/filter/take
  - 消费器 collect/fold/sum、零成本抽象

## 模块与工程化

- 🔵 **模块系统** (in progress)
  - mod / pub / use / as
  - crate 根与文件路径规则
  - pub(crate) 可见性
- 🔵 **Cargo 与 Crate** (in progress)
  - Cargo.toml / Cargo.lock
  - bin/lib crate、workspace
  - crates.io 依赖管理与 features
- 🔵 **测试** (in progress)
  - #[test] 单元测试
  - tests/ 集成测试
  - 文档测试 doctest、#[cfg(test)]

## 并发与异步

- 🔵 **线程与消息传递** (in progress)
  - std::thread::spawn
  - mpsc channel（Do not communicate by sharing）
  - JoinHandle
- 🔵 **共享状态** (in progress)
  - Mutex<T> / RwLock<T>
  - Arc<T> 原子引用计数
  - Send 与 Sync marker trait
- 🔵 **async/await 与 Tokio** (in progress)
  - Future trait 与 .await
  - Tokio 运行时
  - Pin / Select / 并发原语

## 宏与元编程

- 🔵 **声明宏** (in progress)
  - macro\_rules! 与模式匹配
  - vec!/println!/format! 等内置宏
- 🔵 **过程宏与 derive** (in progress)
  - #[derive(Debug, Clone, Serialize)]
  - 属性宏 / 函数式宏
