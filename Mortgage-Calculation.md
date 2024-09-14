# Mortgage Calculator

- Fixed principal amount
- Fixed principal and interest

# Fixed Principal And Interest

Consider:

- $Q$ Total mortgage amount
- $i$ Period interest
- $n$ Total repayment period count

> Unit should be the same between repayment period and interest calculation period

Let $m$ be the monthly repayment amount, let consider how much money left that we need to pay (including principal and interests) at the end of $t$-th period:

Consider $rest(t)$ is the amount of the rest sum of principal and interest after $t$ periods:

| rest(t=?) | Value                                                      |
|-----------|------------------------------------------------------------|
| 0         | $Q$                                                        |
| 1         | $(1+i)Q - m$                                               |
| 2         | $(1+i)^2Q - (1+i)m - m$                                    |
| 3         | $(1+i)^3Q - (1+i)^2m - (1+i)m - m$                         |
| n         | $(1+i)^nQ -$Geometric(start=m, count=n, ratio=(1+i)) |

We noticed that the **second part of the formula is actually a Geometric Series**, so we could use the summation formula to simplify it. In conclusion, in the **last repayment period, the $rest(n)$ will be**:

$$
\begin{aligned}
rest(n) &= (1+i)^nQ - m \frac{1 - (1+i)^n}{-i} \\
&= (1+i)^nQ + m \frac{1 - (1+i)^n}{i}
\end{aligned}
$$

And we already know repayment will be finished at the last period, so we have:

$$
\begin{aligned}
0 &= rest(n)\\
0 &= (1+i)^nQ + m \frac{1 - (1+i)^n}{i} \\
m &= -(1+i)^nQ \frac{i}{1-(1+i)^n}  \\
m &= Q \frac{i(1+i)^n}{(1+i)^n - 1}
\end{aligned}
$$

In conclusion, the monthly payment $m$ could be calculated using:

$$
\begin{aligned}
m &= Q \frac{i(1+i)^n}{(1+i)^n - 1} \\
\end{aligned}
$$

Or:

$$
\begin{aligned}
m &= Q \frac{i(F/P,i,n)}{(F/P, i, n) -1}
\end{aligned}
$$

# Fixed Principal

Things got way more easier in this case, still consider:

- $Q$ Total mortgage amount
- $i$ Period interest
- $n$ Total repayment count (Unit should be identical with the period used in $i$)

Consider the **principal part of monthly payment is always $m$**, then what we need to calculate final monthly payment is **calculating the interest at a specific period $t$**, which could be calculated using following formula:

$$
\begin{aligned}
Interest(t) &= [Q - (t-1)m]i \\
&=Qi - (t-1)mi
\end{aligned}
$$

So the final monthly payment $m_{total}$ formula is:

$$
\begin{aligned}
m_{total}(t) &= Qi - (t-1)mi + m\\
\end{aligned}
$$

# Refs

[Wikipedia - Mortgage Calculator](https://en.wikipedia.org/wiki/Mortgage_calculator#Monthly_payment_formula)