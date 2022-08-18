# Summery
- <kbd>decorator `time_exec`</kbd>

Adds `last_call_elapsed`, `total_time` attributes to a function.

# Contains

## time_exec
```python
from pyuseful.decorators.timing import time_exec

# 'printout=True' prints 'last_call_elapsed' to console on each call
@time_exec(printout=True)
def func():
    sum = 0
    for i in range(100_000):
        sum += i

func()
```