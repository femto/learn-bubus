# s05: expect 与关联

> 先发后等。

## 问题

异步系统里, 你经常要发一个请求事件, 然后等待某个响应事件。
关键是如何匹配到正确的响应。

## 解决方案

`EventBus.expect` 可以等待某类事件, 并通过 `include` / `exclude` 进行过滤。
注意: `expect` 在事件被 dispatch 时触发, 而不是在事件完成时触发。

## 最小代码

```python
import asyncio
from uuid import uuid4
from bubus import EventBus, BaseEvent

class Request(BaseEvent):
    request_id: str

class Response(BaseEvent):
    request_id: str
    payload: str

async def main():
    bus = EventBus()

    req_id = str(uuid4())
    bus.dispatch(Request(request_id=req_id))

    response = await bus.expect(
        Response,
        include=lambda e: e.request_id == req_id,
        timeout=5,
    )
    print(response.payload)

asyncio.run(main())
```

## 试一试

1. 添加 `exclude` 过滤掉错误响应。
2. 用字符串事件名替代事件类。
