# Useful Formulas

This page lists some essential formulas in number theory that are commonly used for problem-solving. Each formula includes a brief explanation of its application.

## 1. Euclidean Algorithm
- **Formula**: 
  \[
  GCD(a, b) = GCD(b, a \mod b)
  \]
- **Description**: This formula is used to compute the greatest common divisor (GCD) of two integers $a$ and $b$. It states that the GCD of $a$ and $b$ is the same as the GCD of $b$ and the remainder of $a$ divided by $b$.

## 2. Modular Inverses
- **Formula**: 
  \[
  a \cdot a^{-1} \equiv 1 \pmod{m}
  \]
- **Description**: The formula defines the modular inverse $a^{-1}$ of $a$ modulo $m$. It exists if and only if $a$ and $m$ are coprime, allowing for division in modular arithmetic.

## 3. Fermat's Little Theorem
- **Formula**: 
  \[
  a^{p-1} \equiv 1 \pmod{p} \quad \text{for prime } p \text{ and } a \not\equiv 0 \pmod{p}
  \]
- **Description**: This theorem is useful for determining the properties of numbers in modular arithmetic, particularly in cryptography and primality testing.

## 4. Sum of First n Natural Numbers
- **Formula**: 
  \[
  S_n = \frac{n(n + 1)}{2}
  \]
- **Description**: This formula gives the sum of the first $n$ natural numbers, which is often used in various number theory problems.

## 5. Prime Counting Function
- **Formula**: 
  \[
  \pi(x) = \text{number of primes } \leq x
  \]
- **Description**: The prime counting function $\pi(x)$ counts the number of prime numbers less than or equal to $x$, providing insights into the distribution of primes.

## 6. Quadratic Formula
- **Formula**: 
  \[
  x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
  \]
- **Description**: This formula is used to find the roots of a quadratic equation $ax^2 + bx + c = 0$. In number theory, it can help determine integer solutions under certain conditions.

---

Feel free to explore these useful formulas and apply them to your number theory problems. If you have additional formulas to share or need further explanations, please contribute to this page!
