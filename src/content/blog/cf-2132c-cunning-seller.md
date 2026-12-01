---
title: "Solving Codeforces 2132C — The Cunning Seller"
description: "A full breakdown of CF Round 1043 C1/C2 (The Cunning Seller): the ternary insight, the greedy for the hard version, and clean C++ code for both."
pubDate: 2026-09-15
tags: ["competitive-programming", "codeforces", "math", "greedy"]
---

This is my write-up for [Codeforces Round 1043 (Div. 3) — 2132C1/C2 "The Cunning Seller"](https://codeforces.com/problemset/problem/2132/C2). The easy and hard versions share one beautiful idea (ternary!), and the hard version adds a greedy on top of it. Rating: ~1400.

## Problem summary

A seller offers deals: one **deal of size `x`** (a non-negative integer) sells $3^x$ watermelons for:

$$
3^{x+1} + x \cdot 3^{x-1} \quad \text{coins}
$$

A buyer wants **exactly $n$ watermelons**.

- **C1 (easy):** reach $n$ using the **least possible number of deals**; minimize the cost.
- **C2 (hard):** reach $n$ using **at most $k$ deals**; minimize the cost. Print `-1` if impossible.

Constraints (hard): $t \le 10^4$, $n, k \le 10^9$.

## The first cheap deals

Let's list the smallest deals:

| $x$ | watermelons | cost | cost per melon |
|-----|-------------|------|----------------|
| 0   | 1           | 3    | 3.00           |
| 1   | 3           | 10   | 3.33           |
| 2   | 9           | 33   | 3.67           |
| 3   | 27          | 108  | 3.83           |

**Observation 1 — building the cost table.** There is a recurrence:

$$
\text{cost}[0] = 3, \qquad \text{cost}[i] = 3 \cdot \text{cost}[i-1] + 3^{i-1}
$$

Why? Because $3^{x+1} + x \cdot 3^{x-1} = 3(3^x + (x-1)3^{x-2}) + 3^{x-1}$, which is exactly $3 \cdot \text{cost}[x-1] + 3^{x-1}$. We only need ~21 entries since $3^{20} > 10^9$.

**Observation 2 — big deals are worse per melon.** Dividing the price by the melon count:

$$
\frac{\text{cost}[x]}{3^x} = 3 + \frac{x}{3}
$$

So a larger deal costs strictly MORE per watermelon. That drives everything.

## C1 (easy): minimum number of deals

Using $3^x$-sized deals to sum to $n$ is exactly representing $n$ **in base 3**. The minimum count of powers of 3 that sum to $n$ is the **sum of the ternary digits** of $n$ — and this representation is unique.

```
n = 8  ->  22 (base 3)  ->  2 deals of 1 + 2 deals of 3  ->  4 deals, cost 26
n = 20 ->  202 (base 3) ->  2 deals of 9 + 2 deals of 1  ->  4 deals, cost 72
```

So read $n$ in ternary, and for each digit $d$ add $d \cdot \text{cost}[\text{position}]$. That's the whole easy version.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    vector<long long> cost;
    long long c = 3, cnt = 1;
    for (int i = 0; i < 21; ++i) {
        cost.push_back(c);
        c = 3 * c + cnt;
        cnt *= 3;
    }

    int t;
    cin >> t;
    while (t--) {
        long long n;
        cin >> n;
        long long ans = 0;
        for (int pos = 0; n; ++pos, n /= 3)
            ans += (n % 3) * cost[pos];
        cout << ans << '\n';
    }
}
```

## C2 (hard): cheapest with a deal budget

Now we may use **at most** $k$ deals. Since small deals are cheaper per melon, the buyer actually wants to use **as many deals as possible**, all as small as possible.

**Step 1 — feasibility.** Let $\text{minK} = $ sum of the ternary digits of $n$. That's the fewest deals you could possibly need. If $\text{minK} > k$, even the minimum is too many → print `-1`.

**Step 2 — the split operation.** A deal of size $3^x$ can be replaced by **three deals of size $3^{x-1}$**:

- melon count stays the same (three $3^{x-1} = 3^x$ melons),
- deal count increases by $2$ (fine — we have budget),
- cost **decreases** by $3^{x-1}$ (from observation 2).

So each split spends 2 units of deal budget and saves $3^{x-1}$ coins. Splitting the **largest** deals first gives the biggest savings per 2 units spent → greedy.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    vector<long long> cost;
    long long c = 3, cnt = 1;
    for (int i = 0; i < 21; ++i) {
        cost.push_back(c);
        c = 3 * c + cnt;
        cnt *= 3;
    }

    int t;
    cin >> t;
    while (t--) {
        long long n, k;
        cin >> n >> k;

        vector<long long> d;   // ternary digits, low to high
        long long minK = 0;
        for (long long x = n; x; x /= 3) {
            d.push_back(x % 3);
            minK += x % 3;
        }

        if (minK > k) {
            cout << -1 << '\n';
            continue;
        }

        // budget of splits; each split consumes 2 extra deals
        long long splits = (k - minK) / 2;

        // Greedily split the largest deals first: i goes high -> low
        for (int i = (int)d.size() - 1; i >= 1; --i) {
            long long take = min(splits, d[i]);
            d[i] -= take;
            d[i - 1] += 3 * take;   // each split: 1 deal -> 3 smaller deals
            splits -= take;
            if (splits == 0) break;
        }

        long long ans = 0;
        for (int i = 0; i < (int)d.size(); ++i)
            ans += d[i] * cost[i];
        cout << ans << '\n';
    }
}
```

## Walking through the samples

$n = 20, k = 14$: ternary digits `[2, 0, 2]`, $\text{minK} = 4$, splits $= \frac{14-4}{2} = 5$.

1. Split the two 9-melon deals (i=2): each becomes 3 deals of 3 melons → digits `[2, 6, 0]`, splits left = 3.
2. Split three of the six 3-melon deals (i=1): each becomes 3 singles → digits `[11, 3, 0]`, splits left = 0.

Cost = $11 \cdot 3 + 3 \cdot 10 = 63$. ✓ (matches the sample output)

$n = 10, k = 10$: digits `[1, 0, 1]`, $\text{minK} = 2$, splits = 4 → fully split: `[10, 0, 0]`, cost $30$. ✓

$n = 8, k = 3$: $\text{minK} = 4 > 3$ → `-1`. ✓

## Complexity

Each test digit-extracts $n$ in base 3, i.e. $O(\log_3 n)$, and scans the digits once. With $\log_3 10^9 \approx 19$, every test is effectively $O(1)$. Total is a few million operations for $t = 10^4$.

## Key takeaways

- **Powers of 3 → think ternary.** Whenever deal sizes are powers of a base, digit representations are almost always the way in.
- **Greedy by marginal cost.** Big deals feel "efficient" but here they're strictly worse per unit — compute the marginal cost to be sure.
- Both versions share one core: the ternary digit sum is the minimum deal count.

If you haven't tried it yet, give it a shot before reading the solution — the aha moment with the cost-per-melon table is worth it.