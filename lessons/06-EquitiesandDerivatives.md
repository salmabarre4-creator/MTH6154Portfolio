# Lesson 6- Equities and their Derivatives 

## 4.3 Log-normal interest rates 

A positive random variable is log-normal if its logarithm is normally distributed. For example, if the accumulation factor $$1+i$$ is modelled as log-normal, then $$\ln(1+i)$$ is normal.

Annual accumulation factors multiply over time. An initial investment of $$P$$ grows to:

$$A_n=P\prod_{t=1}^{n}(1+i_t)$$

Taking logs turns the product of accumulation factors into a sum. This makes the model easier to work with when the annual log accumulation factors are independent and normally distributed.  

## 5.1 Shares 

A share represents part ownership of a company. An investor can earn a return through dividends and changes in the share price. If a share is bought for $$S_0$$, sold for $$S_1$$ and pays a dividend $$D$$ during the holiday period, the return is:

$$R=\frac{S_1-S_0+D}{S_0}$$

## 5.2 Forwards 

A forward contract fixes a price $$K$$ today for buying or selling an asset at a future date. Both parties are obliged to complete the transaction. If the share price at expiry is $$S_T$$, the buyer’s payoff is $$S_T-K$$ and the seller’s payoff is $$K-S_T$$.

## 5.3 Options 

A **call option** gives the buyer the right to buy a share at the strike price $$K$$. A **put option** gives the buyer the right to sell at $$K$$. The buyer pays a premium for this right. 

| option | buyer’s payoff at expiry | when it pays out |
|- - -|- - -|- - -|
| call | $\max(S_T-K,0)$$ | $$S_T>K$$ |
| Put | $$\max(K-S_T,0)$$ | $$S_T<K$$ |

Ignoring interest on the premium, profit equals payoff minus the premium paid. 
