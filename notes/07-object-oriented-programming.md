# Object-Oriented Programming (OOP)

Basic class definition and single inheritance:

```python
class Person:
    def __init__(self, name):
        self.name = name  # Instance attribute

    def greet(self):
        return f"Hello, {self.name}"

# Inheritance
class Student(Person):
    def __init__(self, name, marks):
        super().__init__(name)  # Call parent __init__
        self.marks = marks
```
