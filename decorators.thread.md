# Summery
- <kbd>decorator `repeat_timer`</kbd>

Sets a separate thread that will call a function every set amount of seconds. Returns a Queue-like object that will let you retrieve accumulated results
# Contains

## repeat_timer

```python
from pyuseful.decorators.thread import repeat_timer

import time

@repeat_timer(timer=1, get_nones=False, get_false=False)
def fun(msg):
    print(msg)
    return 1

a = fun("hi")
time.sleep(2)
print(a.get())  # will print [1, 1]
time.sleep(2)
print(a.get())  # will print [1, 1]
a.stop()
```