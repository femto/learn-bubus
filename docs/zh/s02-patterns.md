# s02: 匹配模式

> 监听就是路由。

## 问题

事件名称到底怎么匹配 handler? 你需要一种清晰、可读、可维护的路由方式。

## 解决方案

Bubus 提供三种模式:

1. 事件类: `bus.on(MyEvent, handler)`
2. 事件名字符串: `bus.on("MyEvent", handler)`
3. 通配符: `bus.on("*", handler)`

事件类会自动把 `event_type` 设为类名, 要求是合法标识符。

## 最小代码

```python
import asyncio
from bubus import EventBus, BaseEvent

class UserLogin(BaseEvent):
    user_id: str

async def on_login(event: UserLogin):
    print("typed handler", event.user_id)

async def on_any(event: BaseEvent):
    print("wildcard", event.event_type)

async def main():
    bus = EventBus()
    bus.on(UserLogin, on_login)
    bus.on("UserLogin", on_login)
    bus.on("*", on_any)

    await bus.dispatch(UserLogin(user_id="u-1"))

asyncio.run(main())
```

## 试一试

1. 把事件类型改为字符串注册, 比较 IDE 类型提示的差异。
2. 用 `"*"` 做全局审计, 记录所有事件。
