# Functions & Parameters

```python
# Standard function
def add(a, b):
    return a + b

# Default parameter values
def greet(name="User"):
    return f"Hello, {name}"

# Type annotations
def typed_add(a: int, b: int) -> int:
    return a + b

# Arbitrary arguments (*args & **kwargs)
def process_data(*args, **kwargs):
    # args is a tuple, kwargs is a dictionary
    pass

# Lambda (inline expression)
square = lambda x: x * x
```
