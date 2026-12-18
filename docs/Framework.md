# Framework 参考

`blackengine-code-framework` 1.0.0 · 单入口 `src/Framework.wang` · 纯 Wang，无外部依赖 · 最新 Wang 规范（类方法 + readonly 字段 + List 新方法 + `@Test`）。

## 快速上手

```wang
import "../BlackEngine-Code-Framework/src/Framework.wang" as fw;

let bus = fw.BusNew(64);
let id = bus.Subscribe("player.hit", 0);
let hits = bus.Emit("player.hit", 42, 0.5, "crit"); // → 命中订阅数
bus.SubHits(id);                                     // → 1
```

规则：时间只来自调用方传入的 `dt`，随机只来自 `Rng` 实例；无墙钟、无系统随机、无全局可变状态、无文件/GPU 访问。
同一初始状态 + 同一调用序列在解释器与 native AOT 上结果一致。

## 通用约定

- `StrLess(a, b)`：UTF-8 字节序比较，供所有稳定排序用；不依赖后端 locale。
- 所有排序都用插入排序保持稳定（`Bus` 的订阅排序、`Registry` 的模块排序）。
- 所有"查不到"返回显式哨兵（`-1` / `""` / `seq = -1`），不抛异常。
- `Version()` 返回 `"1.0.0"`。

## 1. 事件总线 `Bus`

| 方法 | 说明 |
| --- | --- |
| `Subscribe(topic, order)` | 返回订阅 id（从 1 递增）；`order` 越小越先收到 |
| `SubscribeOnce(topic, order)` | 投递第一条后自动停用 |
| `Unsubscribe(id)` | 已停用或不存在返回 false |
| `Emit(topic, i, f, s) -> int64` | 按 `order` 升序、同 `order` 按 id 升序投递；返回命中订阅数 |
| `Emit` 记录规则 | 每次 `Emit` 递增 `seq` 并入日志；`cap = 0` 不记日志；满时丢最旧并计 `dropped` |
| `LogCount` / `LogClear` / `LogAt(i)` | 日志查询；越界返回 `seq = -1` 的空事件 |
| `Dropped` / `Delivered` | 被环覆盖的日志数 / 累计投递次数 |
| `SubscriberCount(topic)` / `Count()` | 活跃订阅数（按主题 / 全部） |
| `SubHits(id)` | 该订阅累计被投递次数；未知 id 返回 `-1` |

- `Emit` 只对当前活跃订阅做快照排序：投递中退订不影响本次，下一次才生效。
- `BusNew(cap)`：`cap` 只进日志环形缓冲，`readonly`；订阅表不设上限。

## 2. 模块注册表 `Registry`

| 方法 | 说明 |
| --- | --- |
| `Add(name, priority)` | 注册模块返回下标；空名/重名返回 `-1` 并写 `Error()` |
| `Has(name)` / `Count()` | 查询 |
| `StartAll()` | 按 priority 升序、同优先级按名字字节序升序启动全部启用模块；返回启动数，顺序写入 `order` |
| `StopAll()` | 逆序停掉所有已启动模块；返回停止数 |
| `SetEnabled(name, on)` / `SetPriority(name, priority)` | 改名属性；不存在返回 false |
| `IsStarted(name)` / `Tick(name)` / `TickCount(name)` | `Tick` 只在"已启动且启用"时累加并返回 true |
| `OrderAt(i)` / `OrderCount()` | 上次 `StartAll` 的启动顺序 |

- 同名重复注册报错 `duplicate module: <name>`；空名报 `empty module name`。
- `StartAll` 每次都会重建 `order`；已启动的模块不会重复启动。

## 3. 有限状态机 `Fsm`

| 方法 | 说明 |
| --- | --- |
| `AddState(name)` | 重名/空名返回 false |
| `AddTrans(from, to, trigger)` | 返回转移下标；端点不存在返回 `-1` 并写 `Error()`，不隐式建状态 |
| `GuardLast(needFlag, minValue)` | 给最后一条转移加守卫：`flags` 必须包含 `needFlag` 全部位，且 `value >= minValue`（`minValue` 为内部哨兵 `MinValue()` 时不检查阈值） |
| `CanFire(trigger, flags, value)` | 只读预检，不改变任何计数 |
| `Fire(trigger, flags, value)` | 命中取最先注册的一条；未命中 `rejected += 1` |
| `State()` / `Fired()` / `Rejected()` / `TransCount()` / `Error()` | 状态与计数 |
| `Tick()` / `Ticks(name)` / `Enters(name)` / `Exits(name)` | 当前状态 tick 计数与状态进出次数；未知状态返回 `-1` |

- `FsmNew(initial)` 建机并进入初始状态。
- 状态建机后不会再自动补建：`@go`/转移目标必须已 `AddState`。

## 4. 固定步长调度 `Sched`

| 方法 | 说明 |
| --- | --- |
| `Advance(dtSeconds) -> int64` | 返回本帧执行固定步数；负 `dt` 收敛到 0 |
| `Alpha()` | `acc / step`，给渲染插值用 |
| `Steps()` / `Dropped()` / `Elapsed()` / `Accumulator()` | 固定步数 / 被丢弃步数 / 已推进模拟时间 / 余量 |
| `Step()` / `MaxSteps()` | `readonly` 配置 |
| `Reset()` | 清空 acc / alpha / steps / dropped / elapsed（保留 step 与 maxSteps） |

- `SchedNew(step, maxSteps)`：`step <= 0` 回落到 `1/60`，`maxSteps <= 0` 回落到 `8`。
- 单帧超过 `maxSteps` 的部分计入 `dropped` 并从 `acc` 扣掉，防死亡螺旋。
- 浮点只用在这一层的外壳（`dt` 秒与 `alpha`）；固定步长总数是整数。

## 5. 确定性随机 `Rng`

| 方法 | 说明 |
| --- | --- |
| `Next()` | LCG `(s * 1103515245 + 12345) % 2^31`，返回 `[0, 32767]` 的 15 位值，`calls += 1` |
| `Range(lo, hi)` | 闭区间 `[lo, hi]`；`lo > hi` 自动交换 |
| `Float()` | `[0, 1)`，由 `Next()` 除 32768 得到 |
| `FloatRange(lo, hi)` | `[lo, hi)` 浮点区间；`lo > hi` 自动交换 |
| `Chance(permille)` | 千分比概率；`<= 0` 恒 false，`>= 1000` 恒 true，两者都不消耗随机数 |
| `Shuffle(xs)` | 原地 Fisher-Yates 洗牌（`List<int64>`） |
| `Calls()` / `Seed()` | 已消耗随机数次数 / 当前内部状态 |

- `RngNew(seed)`：`seed` 钳到 `[0, 2^31)`；`seed == 0` 收敛为固定种子 `1`（避免 LCG 在 0 附近退化），负数取绝对值。

## 6. 延迟命令队列 `CmdQueue`

| 方法 | 说明 |
| --- | --- |
| `Push(code, a, b, s)` | 入队；容量满返回 false 并 `rejected += 1`（`cap <= 0` 为不限） |
| `Drain()` | 取走全部命令并清空，保持入队顺序 |
| `Peek()` | 队首预览；空队列返回 `code = -1` 的空命令 |
| `Clear()` / `Count()` / `Rejected()` | 清空 / 当前条数 / 被拒次数 |

- `CmdQueueNew(cap)`；`Cmd` 字段 `code / a / b / s`。

## 7. ID 池 `Ids`

| 方法 | 说明 |
| --- | --- |
| `Next()` | 优先复用回收栈顶（LIFO），否则递增分配 |
| `Release(id)` | 越界（`< start` 或 `>= next`）或重复释放返回 false |
| `Live()` / `FreeCount()` | 存活数 / 回收栈深度 |

- `IdsNew(start)`；`start` 为 `readonly`。
## 8. 冷却计时器 `Cooldown` 与补充 API

- `CooldownNew(duration)`：负时长钳到 0；`Tick(dt) -> bool` 仅在"冷却中 → 就绪"那一帧返回 true；`Reset()` 开始一轮冷却；`Clear()` 立即就绪；`Ready()` / `Remaining()` / `Progress()` / `Duration()`。
- `Bus.UnsubscribeAll() -> int64`：停用全部活跃订阅并返回数量。
- `Registry.Start(name)` / `Stop(name)` / `Remove(name)`：单模块启停与删除（运行中拒绝删除）；`Names()` 按启动顺序返回模块名。
- `Fsm.StateCount()` / `HistoryCount()` / `HistoryAt(i)`：状态数与转移历史（格式 `from>trigger>to`）。
- `Sched.Lerp(a, b)`：用当前 `alpha` 在相邻快照间插值。
- `Rng.PickOr(xs, fallback)`：从列表均匀抽一项，空表返回 fallback。
- `CmdQueue.DrainInto(out)`：把命令追加到已有列表并清空队列，返回追加数。
