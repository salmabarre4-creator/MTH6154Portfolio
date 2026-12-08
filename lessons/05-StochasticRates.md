# Lesson 5- Stochastic Rates 

Future interest rates are often unknown when an investment begins. We model them as random variable to describe both the expected balance and how much it can vary.

## 4.1 A fixed interest rate model 

One random rate $R$ is chosen at the start and applies for the full investment. A deposit $P$ grows to $A_n=P(1+R)^n$$ after $n$ years. If$ $R$ takes values $r_k$$ with probabilities $p_k$, compounded at each possible rate before taking the weighted average:

$$E[A_n]=P\sum_k p_k(1+r_k)^n$$

Using the average rate directly generally gives a lower result.To measure the spread of final balances, use $\operatorname{Var}(A_n)=E[A_n^2]-E[A_n]^$ and its square root for the standard deviation.

For a positive rate, the time to double is $$T=\ln(2)/\ln(1+R)$$. Calculate the doubling time for each possible rate, then take the probability-weighted average to find $$E[T]$$.

## 4.2 A varying interest rate model 

The rate can change each year. Here we assume the annual rates are independent and identically distributed, with mean $$\mu$$ and variance $$\sigma^2$$.

### 4.2.1 Single deposit 

A deposit $P$ grows by multiplying the yearly growth factors: $$A_n=P\prod_{i=0}^{n-1}(1+R_i)$$. Its expected value and variance are:

$$E[A_n]=P(1+\mu)^N,\qquad\operatorname{Var}(A_n)=P^2\left(\big[(1+\mu)^2\big]^n-(1+\mu)^{2n}\right)$$.

### 4.2.2 Regular deposits 

Add the deposit $P_i$ at the start of the year, then apply that year’s interest. Starting with $A_=0$,

$$A_{i+1}=(A_i+P_i)(1+R_i),\quadE[A_{i+1}]=(E[A_i]+P_i)(1+\mu)$$.

With equal deposits $P$ and a mean rate of zero, the expected balance after $n$ years is $nP$.


## 4.3 Log-normally distributed interest rates

A positive varaible $Y$ is log-normal if $\lnY$ is normally distributed. If the annual growth factors $1+R_i$ are i.i.d. $\operatorname{LogNormal}(\mu,\sigma^2)$, taking logs turns their product into a sum. The total growth factor $S_n=A_n\P$ is then $\operatorname{LogNormal}(n\mu,n\sigma^2)$.


For a target balance $K>0$, use the standard normal CDF $\Phi$:

$$\Pr(A_n\le K)=\Phi\!\left(\frac{\ln(K/P)-n\mu}{\sqrt{n}\sigma}\right)$$.

Substract this probability from 1 to find the chance of exceeding tge target. To find a percentile, use $K_p=P\exp(n\mu+\sqrt{n}\sigma\,\Phi{-1}(p))$, with $p=0.25$ for the lower quartile and $p=0.75$ for the upper quartil. 






