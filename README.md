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
