# File Processing

Use a `with` context manager so files close automatically when the block ends:

```python
with open("data.txt", "r") as file:
    content = file.read()
```

## Common File Modes

| Mode | Action | Description |
| --- | --- | --- |
| `"r"` | Read | Opens a text file for reading |
| `"w"` | Write | Creates or overwrites a text file |
| `"a"` | Append | Appends data to the end of a file |
| `"rb"` | Read Binary | Opens a file for reading raw binary data |
