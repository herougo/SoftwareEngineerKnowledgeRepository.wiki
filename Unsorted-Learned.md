### C#

- C# extension methods all you to add functions like i.GreaterThan(0);

### python

- mixing asyncio with decorators: https://stackoverflow.com/questions/42043226/using-a-coroutine-as-decorator

```python
def foo(f):
    async def wrapper(*args, **kwargs):
        return await f(*args, **kwargs)
    return wrapper

@foo
async def boo(*args, **kwargs):
    pass
```

- Quart: https://medium.com/snaptravel/how-we-optimized-service-performance-using-the-python-quart-asgi-framework-and-reduced-costs-by-1362dc365a0

  - Personal notes: CPU context switching: CPU saves the thread state and does something else.