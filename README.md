# BlackEngine-Code-Framework

BlackEngine 官方纯 Wang 游戏逻辑框架：事件总线、模块注册表、有限状态机、固定步长调度、确定性随机、延迟命令队列、ID 池。

零依赖、零系统调用、零全局状态 —— 同一份代码在解释器与 native AOT 上跑出逐位一致的结果。

```wang
import "Framework.wang" as fw;

let reg = fw.RegistryNew();
reg.Add("input", 0);
reg.Add("world", 10);
reg.StartAll();

let s = fw.SchedNew(1.0 / 60.0, 8);
let steps = s.Advance(dt);               // 本帧固定步数
```

## 装

```powershell
# 兄弟目录克隆（与 BlackEngine 平级）
git clone https://github.com/neko233-com/BlackEngine-Code-Framework.git
```

```wang
import "../BlackEngine-Code-Framework/src/Framework.wang" as fw;
```

## 能力

| 模块 | 干什么 | 关键点 |
| --- | --- | --- |
| `Bus` | 主题事件投递 | `order` 升序 + 同序按 id；`SubscribeOnce` 单次订阅；环形日志带 `dropped` |
| `Registry` | 模块注册与生命周期 | 启动序 = priority → 名字字节序；`SetPriority` / `Tick` 计数 |
| `Fsm` | 有限状态机 | 守卫 = 位掩码 + 阈值；`CanFire` 只读预检；端点不存在报错，不隐式建状态 |
| `Sched` | 固定步长 | 单帧步数上限防死亡螺旋，`Alpha` 给渲染插值，`Reset` 可清空 |
| `Rng` | 确定性 LCG | 同种子同序列；`Range` / `Float` / `FloatRange` / `Chance` / `Shuffle` / `Calls` |
| `CmdQueue` | 延迟命令 | 同帧入队帧首 `Drain`，`Peek` 预览，容量超限显式失败 |
| `Ids` | ID 池 | LIFO 复用，越界/重复释放返回 false |

完整 API 与语义约定见 [`docs/Framework.md`](docs/Framework.md)。

## 边界

不做反射、序列化容器、协程 async、全局单例、UI / 渲染 / 资源加载。逻辑骨架之外的事归引擎。

## 测试

```powershell
& wang check src\Framework.wang
& wang test tests -j 1              # 14 passed（解释器）
& wang run examples\Demo.wang
```

## 版本

1.0.0 — 方法式 API；7 个子系统 + `StrLess` 稳定排序工具 + `Version()`。

## License

MIT