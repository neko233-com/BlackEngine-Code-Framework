# AGENTS

- 库名 `blackengine-code-framework` 1.0.0，单入口 `src/Framework.wang`；不要拆多文件（Wang 不跨文件导出类型）。
- 公开 API 全部 PascalCase，类字段 snake_case，内部 helper 可 snake_case。
- 规则：无墙钟、无系统随机、无全局可变状态、无文件/GPU 访问；时间只来自调用方传入的 `dt`，随机只来自 `Rng` 实例。
- 共享可变对象一律 `class` + `new T { 全字段初始化 }`；`struct` 是 POD 值拷贝，不要拿它做模块/总线。
- 最新 Wang 规范：实例操作写成**类方法**（`bus.Subscribe(...)`、`sched.Advance(dt)`），构造器等顶层工厂保留自由函数；`readonly` 字段用于不可变配置（`Bus.cap` / `Sched.step` / `Ids.start`）。
- 新 List 方法优先：`Add` / `AddRange` / `IsEmpty` / `Last` / `IndexOf` / `RemoveAt` / `Clear` / `Set`；类内调用其他方法必须写 `self.Xxx(...)`；`Get/Set/RemoveAt` 下标是 `int32`，循环变量是 `int64` 时要 `as int32`。
- 无三目运算符；`val` / `fn` / `let` 不可作标识符；字符串里裸 `{` 会被当插值，JSON 用 `r##"..."##`。
- `List` 下标 `Get/Set` 需 `as int32`；`Split` 返回定长数组，不要直接喂 `List<string>` 参数。
- 改动后必跑：`wang check src\Framework.wang`、`wang test tests -j 1`（必须 14/14）、`wang run examples\Demo.wang`。
- 新增子系统必须同时补：`docs/Framework.md` 语义约定 + `tests` 用例 + README 能力表一行。
- 不要为了"方便"引入隐藏状态（静态缓存、隐式单例）。确定性是本库存在的唯一理由。