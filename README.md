
# Armstrong Number Checker in Python

## 📌 Overview
This Python program checks whether a given number is an **Armstrong Number**.

An Armstrong Number is a number equal to the sum of its digits, each raised to the power of the total number of digits.

For example:

**153 = 1³ + 5³ + 3³ = 1 + 125 + 27 = 153**

Therefore, 153 is an Armstrong Number.

## 🛠️ Technologies Used
- Python 3
- While Loop
- Modulus Operator (`%`)
- Floor Division Operator (`//`)
- Conditional Statements (`if-else`)
- Type Conversion (`str()`)

## 💻 Source Code

```python
num = 153
temp = num
sum = 0

digits = len(str(num))

while temp > 0:
    digit = temp % 10
    sum += digit ** digits
    temp = temp // 10

if sum == num:
    print("Armstrong Number")
else:
    print("Not Armstrong Number")
```

## ⚙️ How It Works

1. Initialize the number (`num = 153`).
2. Store the original number in a temporary variable.
3. Count the total number of digits using `len(str(num))`.
4. Extract the last digit using the modulus operator (`% 10`).
5. Raise the extracted digit to the power of the total number of digits.
6. Add the result to the sum.
7. Remove the last digit using floor division (`// 10`).
8. Repeat until all digits are processed.
9. Compare the calculated sum with the original number.

## ▶️ Output

```text
Armstrong Number
```

## 🧪 Test Cases

| Input | Expected Output |
|---|---|
| 153 | Armstrong Number |
| 370 | Armstrong Number |
| 371 | Armstrong Number |
| 407 | Armstrong Number |
| 123 | Not Armstrong Number |
| 9474 | Armstrong Number |

## 🎯 Learning Outcomes

- Understanding while loops.
- Working with digits of a number.
- Using modulus and floor division.
- Applying mathematical operations with exponents.
- Implementing conditional logic in Python.

## 👨‍💻 Author
Pranay Jadhao

<img width="646" height="616" alt="image" src="https://github.com/user-attachments/assets/9ee93c26-2761-482a-9be9-a700b4bcc8de" />
