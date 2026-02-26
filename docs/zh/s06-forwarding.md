# s06: 多总线转发

> 总线可组合。

## 问题

当系统变大, 单一 EventBus 会混合太多关注点。你需要拆分总线, 但又能让事件流动起来。

## 解决方案

把一个总线的 `dispatch` 当成另一个总线的 handler。
Bubus 会使用 `event_path` 记录路径, 并避免循环转发。

## 最小代码

```python
import asyncio
from bubus import EventBus, BaseEvent

class Login(BaseEvent[str]):
    user_id: str

async def on_login(event: Login) -> str:
    return f"ok:{event.user_id}"

async def main():
    auth_bus = EventBus(name="Auth")
    main_bus = EventBus(name="Main")

    main_bus.on("*", auth_bus.dispatch)
    auth_bus.on(Login, on_login)

    event = main_bus.dispatch(Login(user_id="u-1"))
    result = await event.event_result()
    print(result)
    print(event.event_path)

asyncio.run(main())
```

## 试一试

1. 再加一个 bus, 串成一条链, 观察 `event_path`。
2. 尝试构成环形转发, 观察循环被阻止。
