# BlackEngine-Code-Framework233

给 BlackEngine / Wang 游戏用的**纯逻辑代码框架**：事件总线、模块注册表、有限状态机、固定步长调度、确定性随机、延迟命令队列、ID 池。

零依赖、零系统调用、零全局状态 —— 同一份代码在 native / WebGPU / 微信小游戏上跑出**逐位一致**的结果。

```wang
import "Framework233.wang" as fw;

let reg = fw.RegistryNew();
fw.RegAdd(reg, "input", 0);
fw.RegAdd(reg, "world", 10);
fw.RegStartAll(reg);

let s = fw.SchedNew(1.0 / 60.0, 8);
let steps = fw.SchedAdvance(s, dt);   // 本帧固定步数
```

## 装

```powershell
# 兄弟目录克隆（与 BlackEngine 平级）
git clone https://github.com/neko233-com/BlackEngine-Code-Framework233.git
```

项目里用相对 import，不打依赖表（Wang 不跨文件导出类型，库内单文件入口）：

```wang
import "../BlackEngine-Code-Framework233/src/Framework233.wang" as fw;
```

## 能力

| 模块 | 干什么 | 关键点 |
| --- | --- | --- |
| `Bus` | 主题事件投递 | `order` 升序 + 同序按 id，投递顺序确定；环形日志带 `dropped` |
| `Registry` | 模块注册与生命周期 | 启动序 = priority → 名字字节序，与注册代码无关 |
| `Fsm` | 有限状态机 | 守卫 = 位掩码 + 阈值；端点不存在直接报错，不隐式建状态 |
| `Sched` | 固定步长 | 单帧步数上限防死亡螺旋，`alpha` 给渲染插值 |
| `Rng` | 确定性 LCG | 同种子同序列；`RngCalls` 可做联机不同步定位 |
| `CmdQueue` | 延迟命令 | 同帧入队帧首 `Drain`，容量超限显式失败 |
| `Ids` | ID 池 | LIFO 复用，越界/重复释放返回 false |

完整 API 与语义约定见 [`docs/Framework233.md`](docs/Framework233.md)。

## 边界

不做反射、序列化容器、协程 async、全局单例、UI / 渲染 / 资源加载。逻辑骨架之外的事归引擎。

## 测试

```powershell
$wang = "..\BlackEngine\build\toolchain\wang.exe"
& $wang check src\Framework233.wang
& $wang test tests -j 1              # 10 passed
& $wang run examples\Demo.wang
```

## 版本

1.0.0 — 首版，7 个子系统 + `StrLess` 稳定排序工具。

## License

MIT