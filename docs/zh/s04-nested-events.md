# s04: 嵌套事件

> 事件会生孩子。

## 问题

复杂任务往往需要拆解成多个子步骤。你希望在 handler 内部触发子事件, 并保持可追踪的因果关系。

## 解决方案

在 handler 内部用 `event.event_bus.dispatch(...)` 触发子事件。
Bubus 会自动记录父子关系, 你可以通过 `event.event_children` 追踪。

## 最小代码

```python
import asyncio
from bubus import EventBus, BaseEvent

class Parent(BaseEvent[str]):
    value: str

class Child(BaseEvent[str]):
    value: str

async def on_child(event: Child) -> str:
    return event.value.upper()

async def on_parent(event: Parent) -> str:
    child = event.event_bus.dispatch(Child(value=event.value))
    completed_child = await child
    return await completed_child.event_result()

async def main():
    bus = EventBus()
    bus.on(Parent, on_parent)
    bus.on(Child, on_child)

    parent = await bus.dispatch(Parent(value="bubus"))
    print(await parent.event_result())
    print([c.event_type for c in parent.event_children])

asyncio.run(main())
```

## 试一试

1. 在父 handler 里触发多个子事件, 比较 `event_children` 数量。
2. 把子事件改成不 `await`, 观察 parent 的完成时机。
