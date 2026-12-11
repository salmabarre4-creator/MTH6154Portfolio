# Lesson 5- Stochastic Rates 

[Back to contents](../README.md)

## Lecture notes

Future interest rates are often unknown when an investment begins. We model them as random variables to describe both the expected balance and how much it can vary.

## 4.1 A fixed interest rate model 

One random rate $R$ is chosen at the start and applies for the full investment. A deposit $P$ grows to $A_n=P(1+R)^n$ after $n$ years. If$ $R$ takes values $r_k$ with probabilities $p_k$, compounded at each possible rate before taking the weighted average:

$$E[A_n]=P\sum_k p_k(1+r_k)^n$$

Using the average rate directly generally gives a lower result. To measure the spread of final balances, use $$\mathrm{Var}(A_n)=E[A_n^2]-E[A_n]^2$$ and its square root for the standard deviation.

For a positive rate, the time to double is $$T=\ln(2)/\ln(1+R)$$. Calculate the doubling time for each possible rate, then take the probability-weighted average to find $$E[T]$$.

## 4.2 A varying interest rate model 

The rate can change each year. Here we assume the annual rates are independent and identically distributed, with mean $$\mu$$ and variance $$\sigma^2$$.

### 4.2.1 Single deposit 

A deposit $P$ grows by multiplying the yearly growth factors: $$A_n=P\prod_{i=0}^{n-1}(1+R_i)$$. Its expected value and variance are:

$$E[A_n]=P(1+\mu)^n,\qquad\mathrm{Var}(A_n)=P^2\left(\big[(1+\mu)^2+\sigma^2\big]^n-(1+\mu)^{2n}\right)$$.

### 4.2.2 Regular deposits 

Add the deposit $P_i$ at the start of the year, then apply that year’s interest. Starting with $A_0=0$,

$$A_{i+1}=(A_i+P_i)(1+R_i),\ qquad E[A_{i+1}]=(E[A_i]+P_i)(1+\mu)$$.

With equal deposits $P$ and a mean rate of zero, the expected balance after $n$ years is $nP$.


## 4.3 Log-normally distributed interest rates

A positive variable $Y$ is log-normal if $lnY$ is normally distributed. If the annual growth factors $1+R_i$ are i.i.d. $\mathrm{LogNormal}(\mu,\sigma^2)$, taking logs turns their product into a sum. The total growth factor $S_n={\frac{A_n}{P}}$ is then $\mathrm{LogNormal}(n\mu,n\sigma^2)$.


For a target balance $K>0$, use the standard normal CDF $\Phi$:

$$\Pr(A_n\le K)=\Phi\left(\frac{\ln(K/P)-n\mu}{\sqrt{n}\sigma}\right)$$.

Subtract this probability from 1 to find the chance of exceeding the target. To find a percentile, use $K_p=P\exp(n\mu+\sqrt{n}\sigma\Phi^{-1}(p))$, with $p=0.25$ for the lower quartile and $p=0.75$ for the upper quartile. 



## Worked example:

I deposit £300 at the start of year 1 and another £200 at the start of year 2. Each year, the account earns either 0% or 10% interest, with both rates equally likely. The rates are chosen independently. 

What is the probability that I have **at least £550** at the end of year 2?

## Solution: 

I apply the first year’s interest to £300, add the second deposit of £200, then apply the second year’s interest. The final balance is 

$$A_2=(300(1+R_0)+200)(1+R_1)$$

| Year 1 rate | Year 2 rate | Final balance |
| --- | --- | --- |
| 0% | 0% | £500 |
| 0% | 10% | £550 |
| 10% | 0% | £530 |
| 10% | 10% | £583 |

Each rate combination has probability $0.5\times0.5=0.25$. The £550 and £583 balances both meet the target, so

$$P(A_2\geq550)=0.25+0.25=0.50$$

There is a **50% chance** that I have at least £550 at the end of year 2.


## Solved Exercises

### Exercise 1- Value of a one year deposit 

I deposit £P at the start of the year of the one-year team. The annual rate is 3% with probability 0.3 and 3.5% with probability 0.7.

**a) Continuous compounding** 

The final balance is $Pe^{0.03}$ if the rate is 3% and $Pe^{0.035}$ if it is 3.5%. Taking the probability weighted average gives 

$$ E[A]=0.3Pe^{0.03}+0.7Pe^{0.035}\approx 1.034070P$$

**b) Effective annual rate** 

The final balance is $$1.03P$$ if the rate is 3% and $$1.0335P$$ if it is 3.5%. The expected balance is 

$$E[A]=0.3(1.03P)+0.7(1.035P)=1.0335P$$

### Exercise 2- Comparing expected growth factors 

**a) Expected interest rate**

$$E[R]=0.3(0.03)+0.7(0.035)=0.0335=3.35\%$$

**b) Growth factor using the expected rate**

$$e^{E[R]}=e^{0.0335}\approx 1.034067$$

**c) Expected growth factor**

$$E[e^R]=0.3e^{0.03}+0.7e^{0.035}\approx 1.034070$$

**d) Why the answers differ?**

In (b), I average the rates first and then apply the exponential. In (c), I apply the exponential to each rate first and then average the resulting growth factors. Since the exponential is strictly convex and the rate can take two different values, $E[e^R]>e^{E[R]}$. The difference is small, so I kept six decimal places to show it.



## Interactive Spreadsheet 

[Download the Laptop savings simulation](../spreadsheets/05-StochasticRates.xlsx)

This spreadsheet simulates 20 possible outcomes for my laptop savings example. It randomly picks an interest rate for each year, then calculates the average final balance and the percentage of trails that reach the savings target. You can change the deposits, interest rates, probability or target. With the original inputs, the exact chance of reaching £550 is 50%. The simulated percentage can vary each time Excel recalculates.
