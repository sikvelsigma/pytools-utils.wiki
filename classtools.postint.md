# <kbd>postinit</kbd>
## Contains:
- <kbd>class `PostInit`</kbd>

Inhereting from `PostInit` adds a call to `__postinit__` method after `__init__` call was completed
- <kbd>metaclass `PostInitMeta`</kbd>

Inhereting from `PostInitMeta` is not advised

---

## Usage:
```python
from pyuseful.classtools.postinit import PostInit

class Test(PostInit):
    # postinit is called immediately after init
    def __init__(self):
        print("this prints on init")
        self.a = 1

    def __postinit__(self):
        print("this prints after init is done")
        print(self.a)

t = Test()
```