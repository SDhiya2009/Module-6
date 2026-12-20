# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
```
class Box:
    def __init__(self, volume):
        self.volume = volume

    def __lt__(self, other):
        if isinstance(other, Box):
            return self.volume < other.volume
        return NotImplemented


if __name__ == "__main__":
    box1 = Box(25)
    box2 = Box(40)

    print(f"Box 1 volume: {box1.volume}")
    print(f"Box 2 volume: {box2.volume}")
    print(f"Is box1 < box2? {box1 < box2}")
    print(f"Is box2 < box1? {box2 < box1}")
```
## Output
```
Box 1 volume: 25
Box 2 volume: 40
Is box1 < box2? True
Is box2 < box1? False
```
## Result
Operator overloading was demonstrated in Python by defining __lt__ in the Box class to compare objects using the less-than operator.
