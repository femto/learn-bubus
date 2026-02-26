# s01: 第一个事件

> 一次 dispatch, 多个 handler。

## 问题

在异步应用里, 你需要把多个模块的动作串起来, 但又不想引入强耦合的调用关系。
直接函数调用会把流程绑死, 复用和测试都变得困难。

## 解决方案

Bubus 把一次业务动作抽象成一个事件, 由 EventBus 分发给多个 handler。

```
caller -> dispatch(Event) -> queue -> handlers -> results
```

## 最小代码

```python
import asyncio
from bubus import EventBus, BaseEvent

class Ping(BaseEvent[str]):
    message: str

async def on_ping(event: Ping) -> str:
    return f"pong: {event.message}"

async def main():
    bus = EventBus()
    bus.on(Ping, on_ping)

    event = bus.dispatch(Ping(message="hi"))
    result = await event.event_result()
    print(result)

asyncio.run(main())
```

## 试一试

1. 再注册一个 handler, 返回不同字符串, 观察 `event.event_results_list()`。
2. 把 `on_ping` 改成同步函数, 观察行为不变。
