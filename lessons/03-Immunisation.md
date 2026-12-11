# Lesson 3 - Immunisation of Assets and Liabilities 

[Back to contents](../README.md)

## Lecture notes 

### 2.1 Measuring the effect of changing interest rates 

**Assets** generate payments that a fund expects to receive, while **liabilities** are payment it owes. To compare them, we discount both sets of cash flows to find their present values. If interest rates rise, positive future payments are worth less today because they are discounted heavily. 

**Duration** measures the average time unit payments are made. For example, if payments in years 2 and 6 are worth the same amount today, the duration is 4 years. If the year 6 payment is worth more today, it pulls the average closer to 6 years.


**Effective duration** measures how sensitive present value is to a small change in the interest rate. A higher effective duration means a larger percentage fall in present value when the rate rises slightly. 

**Convexity** measures the curvature of the present value curve, which helps explain how that sensitivity changes as the interest rate moves. 


### 2.2 Redington immunisation 

Immunisation aims to protect a fund from a shortfall when interest rates change slightly. The surplus is the present value of the assets minus the present value of the liabilities. At the starting interest rate, Redington immunisation requires three conditions. 

1. **Match present value:** The assets and liabilities have the same present value, so the starting surplus is zero

$$V_A(r_0) = V_L(r_0)$$

2. **Match effective durations:** The two present values have the same slope at the starting rate because their present values and effective durations are equal

$$\nu_A(r_0) = \nu_L(r_0)$$

3. **Give the assets greater convexity:** The surplus curves upwards around the starting route. That makes the starting surplus a local minimum, so a sufficiently small rise or fall in the rate gives a positive surplus.

$$c_A(r_0)>c_L(r_0)$$

### 2.3 Immunisation in practice 

With two zero-coupon bonds, use the first two conditions to set up two equations and solve for the two maturity payments. Then check the convexity condition separately. If both bond maturities are shorter than the liability’s duration, a portfolio with positive holdings cannot match that duration.

### Continuous versus yearly compounding 

With **continuous compounding**, discount a payment at a time $t$ by $e^{-rt}$.In this case, effective duration equals duration: $\nu = \tau$.

With **yearly compounding**, discount by $(1+r)^{-t}$. Effective duration is $\nu = \frac{\tau}{1+r}$. The same three immunisation conditions apply. 

## Own example

A charity needs £30,000 in 3 years. It can invest in a 1 year bond and a 7 year bond. The interest rate is 5%, compounded continuously.

a) How much should it invest in each bond? 

$$V_l = Ce^{-rt}$$

$$V_l = 30,000e^{-{0.05}{3}} = 25,821.24$$

$$\tau_A = wt_1 + (1-w)t_2 = \tau_L$$ 

$$w(1) + (1-w(7)) = 3$$

$$7-6w= 3$$

$$w={\frac{2}{3}}$$

$$I_1 = w{V_L}= {\frac{2}3}(25,821.24) = 17,214.16$$

$$I_2 = (1-w){V_L} = {\frac{1}{3}}(25,821.24)= 8,607.08$$

Therefore, the charity should invest £17,214.16 in the 1 year bond and £8,607.08 in the 7 year bond.

b) Does it achieve Redington immunisation? 

Present value and duration already match; for the final check, use the same weights and square the years to calculate convexity: 

### Bonds:

$$({\frac{2}{3}} * 1) + ({\frac{1}{3}} * {7}^{2}) = 17$$

### Payment owed: 

$${3}^{2} = 9$$ 

Yes, the bonds have higher convexity because 17 > 9. All three conditions are met, so the charity is protected against small interest rate changes around 5%. 


## Solved Excersises:

### Exercise 2 - Present value, Duration and Convexity 

The annual interest rate is $4%$, compounded continuously. Calculate the **present value, duration, effective duration and convexity** for each set of cash flows. 

The general formulas are: 
- **Present value:** $$V = \sum_i C_i e^{-rt_i}$$

- **Duration:** $$\tau=\dfrac{\sum_i t_iC_i e^{-rt_i}}{V}$$

- **Effective duration:** $$\nu=\tau$$ under continuous compounding

- **Convexity** $$c=\dfrac{\sum_i t_i^2C_i e^{-rt_i}}{V}$$

**a)** An investment pays £1,000 at the end of year 2 and £500 at the end of year 3

**Present value:**

$$V=1000e^{-0.004(3)}+500e^{-0.004(3)}\approx \text{£}1{,}366.58$$

**Duration:**

$$\tau= \dfrac{2(1000)e^{-0.04(2)}+3(500)e^{-0.04(3)}}{V}\approx 2.3245\text {years}$$

**Effective duration:** 

$$\nu= \tau\ approx 2.3245\text {years}$$

**Convexity:**

$c=\dfrac{2^2(1000)e^{-0.04(2)} + 3^2(500)e^{-0.04(3)}}{V}\approx 5.6225\text {years}^2$

### b) Liability of £1,500 in each in years 3 and year 4 

**Present value:** 

$$V=1500e^{-0.04(3)}+1500e^{-0.04(4)}\approx \text{£}2{,}608.60$$

**Duration:** 

$$\tau=\dfrac{3(1500)e^{-0.04(3)}+4(1500)e^{-0.04(4)}}{V}\approx 3.4900\text {years}$$

**Effective duration:** 

$$\nu=\tau\approx 3.4900\text {years}$$

**Convexity:** 

$$c=\dfrac{3^2(1500)e^{-0.04(3)}+4^2(1500)e^{-0.04(4)}}{V}\approx 12.4300\text{years}^2$$


## Excersise 3- Redington Immunisation 

All amounts are in £ millions. The rate is $r=0.07$, compounded continuously. The funds owes, £20 million in year 10 and £40 million in year 15. It holds $Q$ million in the bank today and a zero coupon bond that pays $P$ million in year 25. 


### a) Find P and Q for the first order immunisation 

**Match present value:** 

$V_A=V_L$

$Pe^{-0.07{25}}+Q=20e^{-0.07(10)}+40e^{-0.07(15)}\approx 23.9292$

The cash $Q$ is already held today, so it present value is $Q$.

**Match durations:** 

$$\tau_A=\tau_L$$

$$\frac{25Pe^{-0.07(25)}+0Q}{V_A}=\frac{10(20)e^{0.07(10)}+15(40)e^{-0.07(15)}}{V_L}$$


$$25Pe^{-0.07(25)}=10(20)e^{-0.07(10)}+15(40)e^{-0.07(15)}$$

**Solve for P, then substitute to find Q:**

$$P=\frac{10(20)e^{-0.07(10)}+15(40)e^{-0.07(15)}}{25e^{-0.07(25)}}\approx 71.1913$$


$$Q=V_L-Pe^{-0.07(25)}\approx 11.5580$$

The fund needs a bond paying £71.19 million in year 25 and £11.56 million in the bank today.

### b) Check Redington immunisation 
Present value and duration already match. The final condition is $$c_A>c_L$$.

**Asset convexity:**

$$c_A=\frac{25^2Pe^{-0.07(25)}+0^2Q}{V_A}\approx 323.1194 {years}^2$$

**Liabiity convexity:**

$$c_L=\frac{10^2(20)e^{-0.07(10)}+15^2(40)e^{-0.07(15)}}{V_L}\approx 173.1194 {years}^2$$


Since $323.1194>173.1194$$ the assists have a greater convexity. All three Redington inductions are satisfied at 7%.


### c) Explain why a 5-year old bond would fail 

With cash today and a 5 year bond, the assets duration is a weighted average of 0 and 5 years, so it can be at most 5 years. The liability duration is a weighted average of 10 and 15 years and it approximately 12.9248 years. The duration do not match, so first order immunisations is impossible. 


## Excel Spreadsheet 

[Download the duration and convexity calculator](../spreadsheets/03-Immunisation.xlsx)

This spreadsheet calculates the present value, duration, effective duration and convexity of two payments under continuous compounding. Change the interest rate, payment years or payment amounts to see how the results update. 






