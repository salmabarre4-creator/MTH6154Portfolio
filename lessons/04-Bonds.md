# Lesson 4 - Bonds

[Back to contents](../README.md)

## Chapter 3- Bonds 

Bonds allow governments and companies to borrow money from investors in exchange for regular coupon payments and a redemption payment at maturity.

The coupon payment is calculated as:

$$C=\frac{Pc}{m}$$

Where $P$ is the face value, $c$ is the annual coupon rate and $m$ is the annual payment frequency.

The fair price of a bond paying annual coupons is the present value of its future cash flows:

$$PV=\sum_{t=1}^{n}\frac{C}{(1+r)^t}+\frac{RP}{(1+r)^n}$$

Where $RP$ is the redemption payment. For zero-coupon bonds, $C=0$. 

The bond yield is the discount rate that equates the present value of future payments to the market price. As yields increase, bond prices decrease because future payments are discounted more heavily.

### 3.2 Term Structure of Interest rates 

Interest rates vary across maturities. Spot rates allow each payment to be discounted using its corresponding maturity:

$$D(T)=\frac{1}{(1+s_T)^T}$$

This represents the present value of £1 received at a time $T$.

Forward rates determine the interest rate agreed today for a future investment period:  

$$f_{n_1,n_2}=\left(\frac{(1+s_{n_2})^{n_2}}{(1+s_{n_1})^{n_1}}\right)^{\frac{1}{n_2-n_1}}-1$$


Under the no-arbitrage principle, investing directly over a longer period must generate the same return as investing over shorter periods with rates secured today. Otherwise, a risk-free profit opportunity would arise.

## Worked example- Bond

An investor is considering purchasing a 2-year bond with a face value of £1000 and annual coupon rate of 6%. The full face value is repaid at maturity. The annual effective market interest rate is 5%.

Calculate the fair price of the bond and determine whether it trades above or below its face value.

### Solution:

**Calculate the annual coupon payment**

$$C=\frac{1000\times0.06}{1}=£60$$

**Identify the cash flows:**

*YEAR 1= £60*

*YEAR 2=£1060*

The final payment includes both the coupon and repayment of the face value.

**Calculate the present value:**

$$PV=\frac{60}{1.05}+\frac{1060}{(1.05)^2}$$

$$PV=£1018.59$$

The bond trades at a premium of £18.59 above its face value.This is because the coupon rate of 6% exceeds the market interest rate of 5%, making its coupon payments more attractive to investors. 

## Solved exercises 

### Exercise 1- Cash flow stream 

A 3-year bond has a face value of £200,000, pays semi-annual coupons at an annual rate of 6% and is redeemable at par.

**Solution:**

Since coupons are paid twice a year, the semi-annual coupon payment is:

$$C=\frac{200000\times0.06}{2}=£6000$$

The total number of coupon payments is:

$$n=3\times2=6$$

|Times (Years)|Cash Flow|
|---|---|
| 0.5 | £6000|
| 1 | £6000 |
| 1.5 | £6000 |
| 2 | £6000 |
| 2.5 | £6000 |
| 3 | £206,000 |

As the bond is redeemable at par, the investor receives the full face value of £200,000 alongside the final coupon payment of £6000 at maturity.



### Exercise 3- Zero coupon bonds and discount factors 

What is the connection between a zero coupon bond and the discount factor?

**Solution:**

A zero coupon bond makes no intermediate coupon payments and only pays its redemption value at maturity.

The present value of a zero coupon bond with face value $P$, redeemable at par, is:

$$PV=P\times D(T)$$

Where the discount factor is:

$$D(T) =\frac{1}{(1+s_T)^T}$$


For a zero coupon bond paying £1 at maturity:

$$PV=1\times D(T)=D(T)$$


Therefore, the discount factor is equal to the current price of a zero coupon bond paying £1 at maturity. Both represent the value today of £1 received in the future.


## Spreadsheet

[Download the Bond Price Calculator](../spreadsheets/04-Bonds.xlsx)

This interactive spreadsheet calculates the fair price of a bond based on its face value, coupon, maturity, payment frequency and market yield. The inputs can be adjusted to explore how changes in the market yield affect bond prices and determine whether a bond trades at a premium, at a discount or at par. This demonstrates the inverse relationship between bond prices and yields.
