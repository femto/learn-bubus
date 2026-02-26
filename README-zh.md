# Learn Bubus -- 从 0 到 1 写出可控的 Python EventBus

[English](./README.md) | [中文](./README-zh.md)

```
                    THE EVENT BUS PATTERN
                    =====================

Publisher --> EventBus.dispatch --> Queue --> process_event
                                  |                     |
                                  v                     v
                               handlers ----------> EventResult
                                  |
                                  v
                              await event

最小模型: dispatch -> queue -> handler -> result -> await
```

**9 个递进式教程, 从第一个事件到可观测与限流。**
**每一节只加一个机制, 保持心智模型清晰。**

> **s01** &nbsp; *"一次 dispatch, 多个 handler"* &mdash; 事件与订阅
>
> **s02** &nbsp; *"监听就是路由"* &mdash; 类名、字符串与通配匹配
>
> **s03** &nbsp; *"结果是数据, 不是日志"* &mdash; event_result 与类型约束
>
> **s04** &nbsp; *"事件会生孩子"* &mdash; 嵌套事件与父子链
>
> **s05** &nbsp; *"先发后等"* &mdash; expect 与关联过滤
>
> **s06** &nbsp; *"总线可组合"* &mdash; 多总线转发与路径追踪
>
> **s07** &nbsp; *"默认顺序, 必要并行"* &mdash; FIFO 与并行 handler
>
> **s08** &nbsp; *"历史是调试利器"* &mdash; 事件树与 WAL 持久化
>
> **s09** &nbsp; *"稳态并发"* &mdash; retry 与信号量限流

---

## 核心模式

```python
bus = EventBus()
bus.on(MyEvent, handler)

pending = bus.dispatch(MyEvent(...))
completed = await pending
result = await completed.event_result()
```

一个事件在队列里流转, handler 写结果, 你用 `await` 和 `event_result()` 取回值。

## 范围说明

本教程聚焦于 Bubus 的核心使用路径, 目标是建立可执行的心智模型。
它不会覆盖所有生产级治理机制, 例如跨进程消息中间件、权限治理、复杂拓扑编排等。

## 快速开始

```sh
git clone https://github.com/browser-use/bubus
cd bubus
pip install -e .
```

```python
import asyncio
from bubus import EventBus, BaseEvent

class HelloEvent(BaseEvent[str]):
    name: str

async def on_hello(event: HelloEvent) -> str:
    return f"hello {event.name}"

async def main():
    bus = EventBus()
    bus.on(HelloEvent, on_hello)
    result = await bus.dispatch(HelloEvent(name="bubus")).event_result()
    print(result)

asyncio.run(main())
```

## 学习路径

```
Phase 1: 基础事件             Phase 2: 编排与联邦
==================            ============================
s01  第一个事件       [1]     s04  嵌套事件          [2]
     dispatch + on              parent / child
     |                           |
     +-> s02  匹配模式   [2]     s05  expect            [3]
             class / str / *          include / exclude
                 |
             s03  结果与类型 [3]   s06  多总线转发      [4]

Phase 3: 运行时能力
==================
s07  FIFO 与并行       [3]
s08  事件树 + WAL      [4]
s09  重试与限流        [5]

[N] = 关键 API 数量
```

## 项目结构

```
bubus/
|
|-- bubus/                 # 库源码
|-- docs/zh/               # 教程文档
|-- tests/                 # 测试用例
+-- README.md              # English 介绍
```

## 文档

教程以心智模型优先: 问题、方案、ASCII 图、最小代码。

| 课程 | 主题 | 格言 |
|------|------|------|
| [s01](./docs/zh/s01-first-event.md) | 第一个事件 | *一次 dispatch, 多个 handler* |
| [s02](./docs/zh/s02-patterns.md) | 匹配模式 | *监听就是路由* |
| [s03](./docs/zh/s03-results.md) | 结果与类型 | *结果是数据, 不是日志* |
| [s04](./docs/zh/s04-nested-events.md) | 嵌套事件 | *事件会生孩子* |
| [s05](./docs/zh/s05-expect.md) | expect 与关联 | *先发后等* |
| [s06](./docs/zh/s06-forwarding.md) | 多总线转发 | *总线可组合* |
| [s07](./docs/zh/s07-queue-parallel.md) | FIFO 与并行 | *默认顺序, 必要并行* |
| [s08](./docs/zh/s08-observability-wal.md) | 事件树与 WAL | *历史是调试利器* |
| [s09](./docs/zh/s09-retry.md) | 重试与限流 | *稳态并发* |

## 许可证

MIT
