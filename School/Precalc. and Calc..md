---

---
---
# **Precalculus I**
## <u>Factor and Remainder Theorems:</u>

When any polynomial of f(x) is divided by x-c, then the remainder is always equal to f(c)

![[Screenshot 2026-11-07 at 5.19.04 PM.png|563]]

Factor theorem says that if (x-c) is a factor of f(x) then c is a zero of f(x)
	This is useful because it means that given a polynomial and one zero you can solve for all other zeros;
* see [[#<u>Finding all zeros of a polynomial using synthetic and a known zero </u>]] for more

## <u>Long Division:</u>
 
- Divide first term of the dividend by the first term of the divisor, this is the GCF of the first nomial
- Write GCF as next term in answer
- Multiply divisor by GCF and subtract the product from the dividend to cancel out the first term
- Repeat these steps all the way down until you are left with an independent number (without a variable)
	- This is your remainder

Quick vocab check (just in case):
- Dividend: the piece being divided into pieces (ie. the 12 in 12/3)
- Divisor: the amount of pieces being divided into (ie. the 3 in 12/3)

Ex:
![[Pasted image 20261107172431.png|558]]
 
***
## <u>Synthetic division:</u>
 
- Remove all variables from numerator, keeping only coefficients
- Take denominator and solve for x
	- ex: 2x-4 ---> 2
	- ex: x<sup>2</sup>-9 ---> ±3
		- For ± you must solve the synthetic division of both the positive and negative reciprocal
- Bring the first digit down
- Now subtract the first digit multiplied by the value of x from the second digit
- repeat until you are left with the last digit (remainder)
 
Ex:
![[Pasted image 20261107175157.png|559]]

***
## <u>Finding polynomials from n<sup>th</sup> degree:</u>

* Take all zeros and factor them into (x-[insert zero]) and create string of all zeros
* if given the exact same amount of zeros as the degree of the polynomial then just list
	* Ex:
	  ![[Pasted image 20261107180209.png|495]]
* If given less zeros than degree solve to however you see fit as answers will vary
	* Ex:
	  ![[Pasted image 20261107180314.png|493]]

---
## <u>Finding all zeros of a polynomial using synthetic and a known zero:</u>

If you know one zero of a polynomial, we can us the factor theorem to know that said zero is a factor and thus can be used with synthetic division to factor

Ex:
![[Drawing 2026-11-07 19.41.12.excalidraw|629]]

---

## <u>Solving Polynomial inequalities:</u>

To solve a polynomial inequality {ex: (x+3)(x-4)(x-3) < 0}; 
* you must first divide it into intervals
	* ie: {(-∞,-4), (-4,-3), (-3, 3), (3,∞)}
* Secondly, test each interval with any x inside of it and figure out if f(x) is less than or greater than zero
* Lastly find all intervals for which satisfy the original inequality and write your answer in interval notation

Ex:
![[Pasted image 20261107201058.png|625]]

---

## <u>Real Zeros of a Polynomial:</u>

#### Quadratic Formula
$$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$
Always returns zeros of a function (where y=0)
can be used with real or complex numbers
#### Cauchy's Bound

![[Pasted image 20261107203107.png|626]]

Effectively, all real zeros of any polynomial lie between the negative largest absolute coefficient over the absolute value of the leading coefficient minus one, and the positive largest absolute coefficient over the absolute value of the leading coefficient plus one.
* to find M take the absolute value of all coefficients (| a<sub>n,n-1,n-2...</sub>|), and pick the largest one
* to find the denominator of M on either side, take the absolute value of the leading coefficient (a<sub>n</sub>)

Ex:
![[Pasted image 20261107203915.png|630]]

#### Ration Root Theorem

![[Pasted image 20261107204048.png|628]]

All rational roots in a polynomial can be found via ±$\frac{p}{q}$
* p is always equal to all possible factors of the final coefficient a<sub>0</sub> (coefficient without an x term)
* q is equal to all possible factors of the leading coefficient a<sub>n</sub>
* R is the quotient of the two

Ex:
![[Pasted image 20261107205311.png|614]]

## <u>Complex Zeros of a polynomial:</u>
 ![[#Quadratic Formula]] 
	Ex:
	![[Pasted image 20261107213113.png|523]]


### Complex Factorization Theorem

![[Pasted image 20261107213210.png|638]]

The number of roots in a complex polynomial with n≥1, is always equal to the degree (n)

NOTE: If a+bi is a zero of a polynomial function f(x), then a-bi is also a zero of f(x)

Ex:
![[Pasted image 20261107214000.png|642]]
![[Pasted image 20261107214036.png|641]]

## <u>Solving for an expression with given roots:</u>

Refer to [[#<u>Finding polynomials from n<sup>th</sup> degree </u>]]

Take an nth degree polynomial
* number of roots is equal to n
* polynomial can be found with f(x)=a(x-c<sub>n</sub>)(x-c<sub>n-1</sub>)...(x-c<sub>1</sub>)
* find all roots
	* remember that for a root of a+bi, there must also be a root of a-bi and vice versa
* plug in roots and then using some known input and output of f(x), solve for a
* complete polynomial by factoring into standard form

Ex:
![[Drawing 2026-11-07 22.42.08.excalidraw|845]]

---




# **Precalculus II**



# **Calculus I**



# **Calculus II**



# **Calculus III**

