# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
```
class Beans:
    def __init__(self, color="Green"):
        self.color = color

    def get_type(self):
        return "Vegetable"

    def get_color(self):
        return self.color


class Mango:
    def __init__(self, color="Yellow"):
        self.color = color

    def get_type(self):
        return "Fruit"

    def get_color(self):
        return self.color


def describe_item(item):
    print(f"Name: {type(item).__name__}")
    print(f"Type: {item.get_type()}")
    print(f"Color: {item.get_color()}")
    print("-" * 25)


if __name__ == "__main__":
    beans = Beans("Green")
    mango = Mango("Golden Yellow")

    for obj in (beans, mango):
        describe_item(obj)
```
## Output
```Name: Beans
Type: Vegetable
Color: Green
-------------------------
Name: Mango
Type: Fruit
Color: Golden Yellow
-------------------------
```
## Result
Polymorphism was demonstrated in Python by creating the Beans and Mango classes with get_type() and get_color() methods and passing their instances to a single generic describe_item() function.
