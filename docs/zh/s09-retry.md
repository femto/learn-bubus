# s09: 重试与限流

> 稳态并发。

## 问题

外部服务不稳定时, handler 需要自动重试, 同时又要限制并发避免雪崩。

## 解决方案

使用 `bubus.helpers.retry` 装饰器, 配合信号量控制并发。

## 最小代码

```python
import asyncio
from bubus import EventBus, BaseEvent
from bubus.helpers import retry

class Fetch(BaseEvent[str]):
    url: str

@retry(retries=3, timeout=5, semaphore_limit=5, semaphore_scope="global")
async def fetch(event: Fetch) -> str:
    await asyncio.sleep(0.1)
    return event.url

async def main():
    bus = EventBus()
    bus.on(Fetch, fetch)

    result = await bus.dispatch(Fetch(url="https://example.com")).event_result()
    print(result)

asyncio.run(main())
```

## 试一试

1. 把 `retries` 改成 1, 观察失败处理。
2. 把 `semaphore_scope` 改为 `"class"` 或 `"self"`, 比较限制范围。
