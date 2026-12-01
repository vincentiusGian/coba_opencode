---
title: "Cramer's Rule, Explained with Full Worked Examples"
description: "A linear algebra primer on Cramer's rule: the determinant formula x_i = det(A_i)/det(A), two fully worked examples (2×2 and 3×3), a proof sketch via the adjugate, and when you should — and really shouldn't — use it."
pubDate: 2026-09-14
tags: ["linear-algebra", "math", "cramers-rule", "determinants"]
---

Let's talk about one of the most elegant ways to solve a small system of linear equations: **Cramer's rule**. It trades the busywork of back-substitution for a set of determinants — and it comes with a clean formula that's worth memorizing once.

## The setup

We want to solve the linear system

$$
A\mathbf{x} = \mathbf{b}
$$

where $A$ is an $n \times n$ matrix, $\mathbf{x}$ and $\mathbf{b}$ are column vectors, and we assume $A$ is **invertible** — equivalently $\det A \neq 0$, which means the system has a *unique* solution.

## The rule

Let $A_i$ be the matrix obtained from $A$ by **replacing the $i$-th column with $\mathbf{b}$**.

Then the $i$-th component of the solution is

$$
\boxed{\;x_i = \frac{\det(A_i)}{\det(A)}\;}
$$

That's it. Solve for each variable by swapping in the right-hand side one column at a time and taking a ratio of determinants.

---

## Worked example ① — a $2 \times 2$ system

Solve

$$
\begin{cases}
2x + 3y = 8 \\
x - y = -1
\end{cases}
$$

Write it in matrix form:

$$
A = \begin{bmatrix} 2 & 3 \\ 1 & -1 \end{bmatrix}, \qquad
\mathbf{b} = \begin{bmatrix} 8 \\ -1 \end{bmatrix}
$$

**Step 1 — compute $\det A$:**

$$
\det A = (2)(-1) - (3)(1) = -2 - 3 = -5
$$

**Step 2 — for $x$, replace column 1 with $\mathbf{b}$:**

$$
A_x = \begin{bmatrix} 8 & 3 \\ -1 & -1 \end{bmatrix}
\quad\Rightarrow\quad
\det(A_x) = (8)(-1) - (3)(-1) = -8 + 3 = -5
$$

**Step 3 — for $y$, replace column 2 with $\mathbf{b}$:**

$$
A_y = \begin{bmatrix} 2 & 8 \\ 1 & -1 \end{bmatrix}
\quad\Rightarrow\quad
\det(A_y) = (2)(-1) - (8)(1) = -2 - 8 = -10
$$

**Step 4 — divide:**

$$
x = \frac{\det(A_x)}{\det(A)} = \frac{-5}{-5} = 1, \qquad
y = \frac{\det(A_y)}{\det(A)} = \frac{-10}{-5} = 2
$$

Check: $2(1) + 3(2) = 8$ ✓ and $1 - 2 = -1$ ✓.

---

## Worked example ② — a $3 \times 3$ system

Now the *real* fun. Solve

$$
\begin{cases}
2x + y + z = 8 \\
x + 3y + z = 12 \\
x + y + 4z = 9
\end{cases}
\qquad\Rightarrow\qquad
A = \begin{bmatrix} 2 & 1 & 1 \\ 1 & 3 & 1 \\ 1 & 1 & 4 \end{bmatrix}, \quad
\mathbf{b} = \begin{bmatrix} 8 \\ 12 \\ 9 \end{bmatrix}
$$

**Step 1 — compute $\det A$** by cofactor expansion along row 1:

$$
\det A = 2\begin{vmatrix} 3 & 1 \\ 1 & 4 \end{vmatrix}
        - 1\begin{vmatrix} 1 & 1 \\ 1 & 4 \end{vmatrix}
        + 1\begin{vmatrix} 1 & 3 \\ 1 & 1 \end{vmatrix}
$$

$$
= 2(12 - 1) - (4 - 1) + (1 - 3)
= 22 - 3 - 2 = 17
$$

**Step 2 — $\det(A_x)$, replace column 1 with $\mathbf{b}$:**

$$
A_x = \begin{bmatrix} 8 & 1 & 1 \\ 12 & 3 & 1 \\ 9 & 1 & 4 \end{bmatrix}
$$

$$
\det(A_x) = 8\begin{vmatrix} 3 & 1 \\ 1 & 4 \end{vmatrix}
          - 1\begin{vmatrix} 12 & 1 \\ 9 & 4 \end{vmatrix}
          + 1\begin{vmatrix} 12 & 3 \\ 9 & 1 \end{vmatrix}
$$

$$
= 8(12 - 1) - (48 - 9) + (12 - 27) = 88 - 39 - 15 = 34
$$

**Step 3 — $\det(A_y)$, replace column 2 with $\mathbf{b}$:**

$$
A_y = \begin{bmatrix} 2 & 8 & 1 \\ 1 & 12 & 1 \\ 1 & 9 & 4 \end{bmatrix}
$$

$$
\det(A_y) = 2\begin{vmatrix} 12 & 1 \\ 9 & 4 \end{vmatrix}
          - 8\begin{vmatrix} 1 & 1 \\ 1 & 4 \end{vmatrix}
          + 1\begin{vmatrix} 1 & 12 \\ 1 & 9 \end{vmatrix}
$$

$$
= 2(48 - 9) - 8(4 - 1) + (9 - 12) = 78 - 24 - 3 = 51
$$

**Step 4 — $\det(A_z)$, replace column 3 with $\mathbf{b}$:**

$$
A_z = \begin{bmatrix} 2 & 1 & 8 \\ 1 & 3 & 12 \\ 1 & 1 & 9 \end{bmatrix}
$$

$$
\det(A_z) = 2\begin{vmatrix} 3 & 12 \\ 1 & 9 \end{vmatrix}
          - 1\begin{vmatrix} 1 & 12 \\ 1 & 9 \end{vmatrix}
          + 8\begin{vmatrix} 1 & 3 \\ 1 & 1 \end{vmatrix}
$$

$$
= 2(27 - 12) - (9 - 12) + 8(1 - 3) = 30 + 3 - 16 = 17
$$

**Step 5 — divide:**

$$
x = \frac{34}{17} = 2, \qquad
y = \frac{51}{17} = 3, \qquad
z = \frac{17}{17} = 1
$$

Double-check against the original equations: $2(2) + 3 + 1 = 8$ ✓, $2 + 3(3) + 1 = 12$ ✓, $2 + 3 + 4(1) = 9$ ✓.

---

## Why does it work? (proof sketch)

Recall two facts about the inverse of a matrix:

$$
A^{-1} = \frac{1}{\det A}\,\operatorname{adj}(A)
$$

where the adjugate $\operatorname{adj}(A)$ is the transpose of the cofactor matrix. If $C_{ji}$ is the $j,i$-cofactor of $A$, then the $(i,j)$ entry of $\operatorname{adj}(A)$ is $C_{ji}$.

Since $\mathbf{x} = A^{-1}\mathbf{b}$, the $i$-th component is the dot product of the $i$-th **row of $A^{-1}$** with $\mathbf{b}$:

$$
x_i = \frac{1}{\det A}\big( C_{1i}\,b_1 + C_{2i}\,b_2 + \cdots + C_{ni}\,b_n \big)
$$

But look at the bracket: it is exactly the **cofactor expansion of $\det(A_i)$ along the $i$-th column**, where $A_i$ has $\mathbf{b}$ in column $i$:

$$
x_i = \frac{C_{1i}b_1 + C_{2i}b_2 + \cdots + C_{ni}b_n}{\det A} = \frac{\det(A_i)}{\det(A)} \quad \blacksquare
$$

The deep reason the rule works: the adjugate inverts $A$ algebraically, and expanding $\det(A_i)$ along column $i$ cancels every contribution except the $i$-th one. It's one of the cleanest results in all of linear algebra.

---

## Geometric intuition

The determinant measures (signed) volume. Let the columns of $A$ be $a_1, a_2, \dots, a_n$; the system is really

$$
x_1a_1 + x_2a_2 + \cdots + x_na_n = \mathbf{b}
$$

Swapping column $i$ of $A$ for $\mathbf{b}$ computes the volume of the parallelepiped spanned by "everything except $a_i$, plus $\mathbf{b}$". The ratio of volumes is then exactly the coordinate $x_i$:

$$
x_i = \frac{\text{vol of parallelepiped with } a_i \text{ replaced by } \mathbf{b}}{\text{vol of original parallelepiped}}
$$

So **Cramer's rule is literally a volume ratio**. That picture is why the formula isn't arbitrary.

---

## When to use it — and when (almost) never

Cramer's rule is beautiful, but it's mostly a **theoretical tool**:

- ✅ **Small systems** ($2 \times 2$, $3 \times 3$) by hand, especially when you just want one variable and not the whole solution.
- ✅ **Symbolic formulas** — if you need $x_i$ as an explicit algebraic expression (e.g., deriving interpolation coefficients), Cramer's rule gives it directly.
- ✅ **Proofs** — the determinantal expression for the inverse springs from exactly this idea.

- ❌ **Large systems.** Computing one $n \times n$ determinant via cofactor expansion is $O(n!)$ — check the arithmetic in the $3 \times 3$ example above; it gets brutal fast. And the rule needs **det(A), det(A₁), …, det(Aₙ)**, i.e. $n + 1$ determinants.
- ❌ **Numerically.** Determinant-based formulas tend to be ill-conditioned for big or nearly-singular matrices. For anything beyond toy size, use Gaussian elimination ($O(n^3)$) or an LU/QR factorization.

For $n > 3$, treating Cramer's rule as a computational method is a great way to make a computer cry. But as a formula, it's one of the most satisfying results you'll meet: *solve the system by replacing a column, one variable at a time.*

## TL;DR

For an invertible system $A\mathbf{x} = \mathbf{b}$:

$$
x_i = \frac{\det(A_i)}{\det(A)}
\qquad\text{where } A_i \text{ is } A \text{ with column } i \text{ swapped for } \mathbf{b}.
$$

Swap. Determinant. Divide. Repeat for each variable.