### GCD and LCM

**GCD (Greatest Common Divisor)**, also known as HCF (Highest Common Factor), is the largest integer that divides two or more numbers without leaving a remainder. It represents the common factors shared by the numbers. The most efficient way to compute GCD is using the **Euclidean Algorithm**, based on the identity:

gcd(a, b) = gcd(b, a % b)

This method repeatedly reduces the problem size, making it highly efficient even for large integers.

---

**LCM (Least Common Multiple)** is the smallest positive integer that is divisible by two or more numbers. It represents the common multiple shared by the numbers and is widely used in problems involving cycles, synchronization, and scheduling.

LCM can be computed using GCD:

lcm(a, b) = (a × b) / gcd(a, b)

---

### Key Properties

* gcd(a, b) × lcm(a, b) = a × b
* If gcd(a, b) = 1 → numbers are **co-prime**
* GCD uses **minimum powers of primes**, while LCM uses **maximum powers**

---

### Applications

* Simplifying fractions
* Solving number theory problems
* Cryptography (e.g., RSA algorithm)
* Scheduling and periodic events
* Algorithm design and optimization

---

### Summary

* **GCD → Common divisor (intersection logic)**
* **LCM → Common multiple (union logic)**

These concepts form a fundamental building block in mathematics, computer science, and quantitative problem-solving.

# 📊 Quantitative Finance Demo: Irrational Numbers in Real-World Computation

## 🚀 Overview

This project demonstrates how fundamental mathematical concepts—especially **irrational numbers and number theory**—play a critical role in real-world applications like **algorithmic trading and financial risk modeling**.

The implementation focuses on **volatility (standard deviation)**, a core metric in quantitative finance, which inherently involves **irrational numbers** due to square root operations.

---

## 🧠 Mathematical Background

In finance, volatility is defined as:

σ = √variance

* Variance is computed from returns
* The square root introduces **irrational numbers**
* These cannot be represented exactly in computers → approximated using floating-point arithmetic

### Key Concepts Used:

* Real Numbers (ℝ)
* Irrational Numbers (e.g., √2, √variance)
* Numerical approximation
* Basic statistics (mean, variance)

---

## 📌 Problem Statement

Given a series of stock prices:

* Compute **returns**
* Calculate **variance**
* Derive **volatility (σ)**

This pipeline is widely used in:

* Risk modeling
* Portfolio optimization
* Algorithmic trading systems

---

## ⚙️ Implementation Details

### Steps:

1. **Input price data**
2. Compute **daily returns**
3. Calculate **mean return**
4. Compute **variance**
5. Apply square root → **volatility**

---

## 🧾 Code

```python
import numpy as np

# Example stock prices
prices = [100, 102, 101, 105, 107, 106]

# Step 1: Calculate returns
returns = []
for i in range(1, len(prices)):
    r = (prices[i] - prices[i-1]) / prices[i-1]
    returns.append(r)

# Step 2: Mean return
mean_return = sum(returns) / len(returns)

# Step 3: Variance
variance = sum((r - mean_return)**2 for r in returns) / len(returns)

# Step 4: Volatility (Irrational number)
volatility = variance ** 0.5

print("Returns:", returns)
print("Variance:", variance)
print("Volatility (σ):", volatility)
```

---

## 📈 Sample Output

```
Returns: [0.02, -0.0098, 0.0396, 0.0190, -0.0093]
Variance: 0.0004...
Volatility: 0.0201...
```

---

## 🔍 Key Observations

* The volatility value is typically **irrational**
* Python approximates it using floating-point precision
* This reflects real-world limitations in numerical computing

---

## 💡 Real-World Applications

### 📊 Quantitative Finance

* Volatility estimation
* Risk-adjusted returns
* Portfolio optimization

### 📉 Algorithmic Trading

* Signal normalization
* Risk thresholds
* Strategy evaluation

### 🤖 Machine Learning

* Loss functions
* Gradient-based optimization
* Continuous parameter spaces

---

## ⚠️ Important Notes

* Irrational numbers cannot be stored exactly → always approximated
* Floating-point precision can introduce small errors
* In high-frequency trading, precision handling is critical

---

## 🔧 Possible Extensions

* Use real market data (via APIs like Zerodha, Yahoo Finance)
* Implement rolling volatility
* Add Sharpe Ratio calculation
* Integrate with ML models
* Build full risk management pipeline

---

## 🧩 Conceptual Insight

This project bridges:

**Mathematics → Computation → Finance**

* Number Theory → Structure
* Real Numbers → Continuity
* Irrational Numbers → Real-world modeling

👉 Modern trading systems rely heavily on these mathematical foundations.

---

## 📚 Learning Outcomes

After this project, you will understand:

* How irrational numbers appear in real systems
* How mathematical theory translates into code
* How basic statistics power financial models

---

## 🙌 Conclusion

Even simple financial computations like volatility involve deep mathematical concepts such as **irrational numbers and real analysis**.

Understanding these foundations gives you an edge in:

* Quantitative finance
* Machine learning
* Algorithmic system design

---

## 🔗 Future Work

* Black-Scholes Model (uses √time)
* Monte Carlo Simulation
* Reinforcement Learning in trading
* Risk-first quantitative pipelines

---

⭐ If you found this useful, consider extending it into a full **quant trading system**!

