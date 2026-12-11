# Lesson 6- Equities and their Derivatives 

[Back to contents](../README.md)

## Lecture notes 

## 4.3 Log-normal interest rates 

A positive random variable is log-normal if its logarithm is normally distributed. For example, if the accumulation factor $$1+i$$ is modelled as log-normal, then $$\ln(1+i)$$ is normal.

Annual accumulation factors multiply over time. An initial investment of $$P$$ grows to:

$$A_n=P\prod_{t=1}^{n}(1+i_t)$$

Taking logs turns the product of accumulation factors into a sum. This makes the model easier to work with when the annual log accumulation factors are independent and normally distributed.  

## 5.1 Shares 

A share represents part ownership of a company. An investor can earn a return through dividends and changes in the share price. If a share is bought for $$S_0$$, sold for $$S_1$$ and pays a dividend $$D$$ during the holding period, the return is:

$$R=\frac{S_1-S_0+D}{S_0}$$

## 5.2 Forwards 

A forward contract fixes a price $$K$$ today for buying or selling an asset at a future date. Both parties are obliged to complete the transaction. If the share price at expiry is $$S_T$$, the buyer’s payoff is $$S_T-K$$ and the seller’s payoff is $$K-S_T$$.

## 5.3 Options 

A **call option** gives the buyer the right to buy a share at the strike price $$K$$. A **put option** gives the buyer the right to sell at $$K$$. The buyer pays a premium for this right. 

| option | buyer’s payoff at expiry | when it pays out |
|- - -|- - -|- - -|
| call | $\max(S_T-K,0)$  | $$S_T>K$$ |
| Put | $$\max(K-S_T,0)$$ | $$S_T<K$$ |

Ignoring interest on the premium, profit equals payoff minus the premium paid. 


# Worked example - Buying a call option 

An investor pays a premium of £4 per share for a call option with a strike price of £50. At expiry, the share price is £58. Find the payoff, profit and break-even share price. 

## Payoff 

The investor can buy the share for £50 when it is worth £58, so the payoff is: 

$$\text{Payoff}=\max(58-50,0)=\text{£}8$$

## Profit 

After deducting the £4 premium, the investor makes a profit of:

$$\text{Profit}=8-4=\text{£}4$$

## Break-even share price

To break even, the payoff must exactly cover the £4 premium. The share price must therefore be £4 above the strike price:

$$\text{Break-even share price }=50+4\text{£}54$$


## Solved Excersise 

### Excersise 1- Forwards and options 

**a) Forward contract:**

A forward contract is an agreement to buy or sell an asset on a specified future date at a price agreed today. Both parties are obliged to complete the trade.

**b) European call option:**

A European call option gives the holder the right to buy the underlying asset at the strike price. The holder can exercise this right only on the expiry date.

**c) American put option:**

An American put option gives the holder the right to sell the underlying asset at the strike price. The holder can exercise this right at any time up to and including the expiry date.

### Excersise 3- Put-call parity 

For a European call and put on the same non-dividend-paying share, with the same strike price and expiry date, put-call parity is 

$$C_0+Ke^{-rT} = P_0+S_0$$

Here, $$C_0$$ and $$P_0$$ are today’s call and put prices, $$s_0$$ is today’s share price, $$K$$ is the strike price, $$r$$ is the continuously compounded risk-free interest rate, and $$T$$ is the time to expiry in years.

The term $$Ke^{-rT}$$ is the present value of paying $$K$$ at expiry. Both sides have the same value at expiry, $$\max(S_T,K)$$, so they must cost the same today.


## Interactive spreadsheet 

[Download the Equity Valuation Calculator](../spreadsheets/06-EquityValuation.xlsx)

The calculator uses the constant-growth dividend discount model to estimate the value of a share. Change the most recent dividend, required return or dividend growth rate in cells B3-B5 to see how the estimated price changes. 

The comparison table shows that, with a £2.00 most recent dividend and an 8% required return, increasing dividend growth from 2% to 4% raises the estimated share price from £34.00 to £52.00. The model requires the growth rate to be below the required return. 
