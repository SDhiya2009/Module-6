# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
```
class Rectangle:
    def __init__(self, length=8, breadth=4):
        self.__length = length
        self.__breadth = breadth

    def display_dimensions(self):
        print(f"Length: {self.__length}")
        print(f"Breadth: {self.__breadth}")


if __name__ == "__main__":
    rect = Rectangle()
    rect.display_dimensions()
```
## Output
```
Length: 8
Breadth: 4
```
## Result
Encapsulation was implemented in Python using the Rectangle class with private member variables __length and __breadth, initialized inside __init__() and accessed through a class method after instantiating an object.
