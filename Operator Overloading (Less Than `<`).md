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

<img width="446" height="536" alt="image" src="https://github.com/user-attachments/assets/e5b5693b-b2c3-4962-9c5d-0ade0a682dcd" />

## Output
<img width="251" height="70" alt="image" src="https://github.com/user-attachments/assets/ecaa420c-781c-4d19-943e-36d11521c32e" />

## Result
A Python program demonstrating operator overloading for the less-than (<) operator was written by defining class A with init() to store attribute a and lt() to compare self.a with o.a, instantiating ob1 (2) and ob2 (3), and evaluating print(ob1 < ob2) to print "ob1 is less than ob2".
