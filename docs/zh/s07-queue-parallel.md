# s07: FIFO 与并行

> 默认顺序, 必要并行。

## 问题

事件处理需要稳定顺序, 但有时又需要并行提升吞吐。如何两者兼得?

## 解决方案

Bubus 默认按 FIFO 顺序串行执行 handler。
如果需要并行, 在构造时打开 `parallel_handlers=True`。

## 最小代码

```python
import asyncio
from bubus import EventBus, BaseEvent

class Work(BaseEvent):
    idx: int

async def slow(event: Work):
    await asyncio.sleep(0.1)
    return event.idx

async def main():
    bus = EventBus(parallel_handlers=False)
    bus.on(Work, slow)

    for i in range(3):
        bus.dispatch(Work(idx=i))

    await bus.wait_until_idle()

asyncio.run(main())
```

## 试一试

1. 把 `parallel_handlers=True`, 再加第二个 handler, 比较总耗时。
2. 观察 FIFO 顺序下日志的顺序变化。
