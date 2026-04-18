
# probability-exp1
# 📌 Experiment: Mean and Variance of Discrete Distribution

## 🎯 Aim
To write a Python program to calculate the **mean** and **variance** of a discrete probability distribution.

---

## 🧠 Theory
For a discrete probability distribution:

- Mean (Expected Value):  
  μ = Σ (xi * pi)

- Variance:  
  σ² = Σ (xi² * pi) − (μ)²

Where:  
- xi = values  
- pi = probabilities  

---

## 💻 Program
```python
# Program to find Mean and Variance

n = int(input("Enter number of values: "))

x = []
p = []

print("Enter values of x:")
for i in range(n):
    x.append(float(input()))

print("Enter probabilities:")
for i in range(n):
    p.append(float(input()))

mean = 0
for i in range(n):
    mean += x[i] * p[i]

ex2 = 0
for i in range(n):
    ex2 += (x[i] ** 2) * p[i]

variance = ex2 - mean**2

print("Mean =", mean)
print("Variance =", variance)
```
## output 

<img width="694" height="456" alt="image" src="https://github.com/user-attachments/assets/73c4da7c-5ec9-4f00-8295-b58ca4c35633" />
## result 
hence the expected result is obtained 
