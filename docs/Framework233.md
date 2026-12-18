# Framework233 参考

`blackengine-code-framework233` 1.0.0 · 单入口 `src/Framework233.wang` · 纯 Wang，无外部依赖。

设计前提：**不碰墙钟、不碰系统随机、不碰文件与 GPU**。所有时间由调用方传 `dt`，所有随机来自 `Rng` 实例，所有共享可变对象是 `class`（引用语义）。这样同一份逻辑能在 native / WebGPU / 微信小游戏三个后端跑出完全一致的结果，也让回放、录像、联机校验可以只交换输入。

---

## 1. 事件总线 `Bus`

```wang
let bus = fw.BusNew(64);                       // 64 = 事件日志环形容量，0 = 只投递不留痕
let id = fw.BusSubscribe(bus, "player.hit", 10); // order 数值小的先收到
fw.BusEmit(bus, "player.hit", 42, 0.5, "crit");  // → 命中数
fw.BusUnsubscribe(bus, id);
```

| 函数 | 说明 |
| --- | --- |
| `BusNew(cap)` | `cap <= 0` 关闭日志，只做投递 |
| `BusSubscribe(bus, topic, order)` | 返回订阅 id，id 单调递增 |
| `BusUnsubscribe(bus, id)` | 已退订再退返回 `false` |
| `BusEmit(bus, topic, i, f, s)` | 返回命中订阅数；投递顺序 = `order` 升序，同 `order` 按 id 升序（与注册先后无关，便于确定性复现） |
| `BusSubscriberCount` / `BusCount` | 某 topic 的活跃订阅数 / 全部活跃订阅数 |
| `BusLogCount` / `BusLogAt` / `BusDropped` / `BusDelivered` | 日志读回与统计 |
| `SubHits(bus, id)` | 该订阅累计命中次数，未知 id 返回 `-1` |

语义约定：

- 事件体固定四段 `seq / topic / i / f / s`，够用就够用，不搞动态 payload —— 动态 payload 在 AOT 和跨语言边界上都是麻烦源。
- 环形日志满时丢**最旧**一条并累加 `dropped`，`seq` 不回绕，可当帧号用。
- `BusEmit` 内部只对当前活跃订阅做快照排序，副本里退订不影响本次投递，下一次才生效。
- 订阅表只增不删标记（`active = false`）以避免下标漂移；长期跑大量瞬时订阅的场景请自行 `BusSubscribe` 复用或按 topic 分多个 `Bus`。

## 2. 模块注册表 `Registry`

```wang
let reg = fw.RegistryNew();
fw.RegAdd(reg, "input", 0);
fw.RegAdd(reg, "audio", 5);
fw.RegStartAll(reg);          // → 启动数，顺序写入 reg.order
fw.RegTick(reg, "audio");
fw.RegStopAll(reg);           // 逆序停止
```

- 启动顺序：`priority` 升序，同优先级按**名字字节序**（不是注册序），所以改注册代码不会偷偷改变启动顺序。
- `RegAdd` 重名或空名返回 `-1` 并把原因写进 `RegError(reg)`，不抛异常。
- `RegTick` 只对"已启动且启用"的模块计数，返回 `false` 表示这次没算。
- `RegStopAll` 不需要先 `RegStartAll`，直接对 `started` 标记操作。

## 3. 有限状态机 `Fsm`

```wang
let f = fw.FsmNew("idle");
fw.FsmAddState(f, "walk");
fw.FsmAddState(f, "run");
fw.FsmAddTrans(f, "idle", "walk", "move");
fw.FsmAddTrans(f, "walk", "run", "sprint");
fw.FsmGuardLast(f, 4, 40);          // 需要 flags 位 2，且 value >= 40
fw.FsmFire(f, "sprint", 6, 60);     // → true，进入 run
```

- `FsmAddTrans` 端点不存在返回 `-1` 并写 `error`：**不隐式建状态**，拼错状态名会当场暴露。
- 转移命中规则：当前状态 + `trigger` 相等 + 守卫通过 + 取**最先注册**的一条；未命中累加 `rejected`。
- 守卫由 `needFlag`（位掩码，全部命中）+ `minValue`（闭区间下界，默认无下界）组成，`FsmGuardLast` 只作用于最后注册的那条，方便链式写法。
- 计数器：每状态 `enters / exits / ticks`，每条转移 `takes`，全局 `fired / rejected`。够做成就、埋点和可观测性。

## 4. 固定步长 `Sched`

```wang
let s = fw.SchedNew(1.0 / 60.0, 8);   // step, 单帧最多步数
let steps = fw.SchedAdvance(s, dt);   // 本帧该跑几次固定步
let a = fw.SchedAlpha(s);             // 0..1 插值系数，给渲染用
```

- `dt < 0` 归零，不倒退；`step <= 0` 回落 `1/60`，`maxSteps <= 0` 回落 `8`。
- 超过 `maxSteps` 的部分直接丢弃并计入 `dropped`（防死亡螺旋，卡顿时宁可慢放不要雪崩）。
- `SchedReset` 清空 `acc / alpha / steps / dropped / elapsed`，场景切换用。

## 5. 确定性随机 `Rng`

```wang
let r = fw.RngNew(20261218);
fw.RngNext(r);            // 0..32767
fw.RngRange(r, 90, 110);  // 闭区间，lo>hi 自动交换
fw.RngFloat(r);           // [0,1)
fw.RngChance(r, 250);     // 25.0%（千分比）
fw.RngShuffle(r, xs);     // 原地 Fisher-Yates
```

- LCG：`s = (s * 1103515245 + 12345) % 2^31`，取高位输出。同种子在任何后端、任何编译模式下序列完全一致，**这是给回放/联机用的，不是给密码学用的**。
- 种子 0 被替换为 233（LCG 在 0 附近退化）。
- `RngCalls` 可用来校验"同一次战斗两边调用次数是否一致"，联机不同步时第一个找的就是它。

## 6. 延迟命令队列 `CmdQueue`

```wang
let q = fw.CmdQueueNew(64);
fw.CmdPush(q, 1, entityId, 0, "play-se");
let cmds = fw.CmdDrain(q);   // 取走全部并清空，保持入队顺序
```

- tick 内只入队，帧首 `Drain` 统一执行，避免"边遍历边改"的经典崩法。
- 超容量返回 `false` 并累加 `rejected`，不静默丢弃。
- `cap <= 0` 表示不限容量。

## 7. ID 池 `Ids`

```wang
let ids = fw.IdsNew(1);
let a = fw.IdsNext(ids);
fw.IdsRelease(ids, a);
fw.IdsNext(ids);   // 复用 a
```

- 释放越界或重复释放返回 `false`；`IdsLive` 是当前借出数。
- 复用的是 LIFO（最近释放的先给），对缓存局部性友好。要严格 FIFO 就换成 `Queue`。

---

## 工具函数

| 函数 | 说明 |
| --- | --- |
| `Version()` | `"1.0.0"` |
| `StrLess(a, b)` | 字节序字典比较，用于稳定排序；`RegStartAll` 内部用它 |

## 测试

```powershell
$wang = "..\BlackEngine\build\toolchain\wang.exe"
& $wang check src\Framework233.wang
& $wang test tests -j 1        # 10 passed
& $wang run examples\Demo.wang
```

## 明确不做

- 不做反射 / 序列化 / 依赖注入容器：Wang 是静态编译，容器化只会把编译期错误推到运行期。
- 不做协程与 async：状态机 + 命令队列足够表达游戏逻辑，异步在 AOT 和热更解释两条路径上语义不一致。
- 不做全局单例：所有对象显式传递，测试才能并行。
- 不做 UI / 渲染 / 资源加载：那是引擎的活，本库只负责逻辑骨架。