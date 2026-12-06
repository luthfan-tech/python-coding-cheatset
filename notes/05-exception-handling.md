# Exception Handling

Handle runtime errors cleanly with `try` / `except` / `else` / `finally`:

```python
try:
    # Code block that might raise an error
    value = 10 / 0
except ZeroDivisionError as e:
    print(f"Intercepted Mathematical Exception: {e}")
except (ValueError, TypeError) as e:
    print(f"Intercepted Data Type Error: {e}")
else:
    print("Process executed with no errors.")
finally:
    print("Cleanup complete. This block always runs.")
```
