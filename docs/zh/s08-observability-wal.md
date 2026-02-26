# s08: 事件树与 WAL

> 历史是调试利器。

## 问题

当事件链变长, 你需要知道每个 handler 的执行情况和因果关系。
此外, 长时间运行时还需要有持久化记录。

## 解决方案

1. 使用 `log_eventbus_tree` 打印事件树
2. 设置 `wal_path` 写入 JSONL
3. 通过 `max_history_size` 控制内存

## 最小代码

```python
import asyncio
from bubus import EventBus, BaseEvent
from bubus.logging import log_eventbus_tree

class Task(BaseEvent):
    name: str

async def handle(event: Task):
    return event.name

async def main():
    bus = EventBus(wal_path="./events.jsonl", max_history_size=100)
    bus.on(Task, handle)

    await bus.dispatch(Task(name="demo"))
    await bus.wait_until_idle()

    print(log_eventbus_tree(bus))
    await bus.stop(clear=True)

asyncio.run(main())
```

## 试一试

1. 打开 `events.jsonl` 查看事件序列化内容。
2. 把 `max_history_size=None`, 观察内存占用的变化。
