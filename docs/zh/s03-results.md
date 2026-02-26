# s03: 结果与类型

> 结果是数据, 不是日志。

## 问题

事件 handler 返回的值应该如何收集? 如何保证返回类型一致, 避免运行时混乱?

## 解决方案

Bubus 为每个 handler 维护 `EventResult`, 并提供聚合方法:

1. `event.event_result()` 获取第一个有效结果
2. `event.event_results_list()` 获取所有结果
3. `BaseEvent[T]` 声明返回值类型, 运行时校验

## 最小代码

```python
import asyncio
from bubus import EventBus, BaseEvent

class SumEvent(BaseEvent[int]):
    a: int
    b: int

def add(event: SumEvent) -> int:
    return event.a + event.b

async def main():
    bus = EventBus()
    bus.on(SumEvent, add)

    event = bus.dispatch(SumEvent(a=3, b=4))
    value = await event.event_result()
    print(value)

asyncio.run(main())
```

## 试一试

1. 再加一个 handler 返回不同结果, 观察 `event.event_results_list()`。
2. 把 handler 返回类型改为 `str`, 观察类型校验的报错。
