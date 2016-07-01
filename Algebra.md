>###**Namespace**: RedMath

This class is meant to handle all of the common mathematical functions that one may need.
It handles the simpler functions in mathematics e.g. Power, Root, Log, Floor, etc.

## Power(**double** _b_, **double** _x_)
Returns _b_ raised to the _x_ power.

### Parameters:
* **double** _b_ : The base of the power
* **double** _x_ : The power to raise _b_ to

***

## Factorial(**ulong** _x_)
Returns the factorial of _x_.

### Parameters:
* **uint** _x_ : The value to get the factorial of

***

## Exponent(**double** _x_)
Returns _e_ raised to the _x_ power.

### Parameters:
* **double** _x_ : The power to raise _e_ to

***

## Exponent(**Complex** _z_)
Returns _e_ raised to the complex _z_ power.

### Parameters:
* **double** _z_ : The complex power to raise _e_ to

***

## IntExponent(**int** _x_)
Returns _e_ raised to the _x_ power. Faster then calculating the real exponent - Meant to be used in highly optimised environments.

### Parameters:
* **int** _x_ : The integer power to raise _e_ to

***

## NaturalLogarithm(**double** _x_)
Returns the natural logarithem of _x_ (ln(_x_)).

### Parameters:
* **double** _x_ : The value to solve the natural logarithem for

***

## Sign(**double** _x_)
Returns the sign of _x_ :
* _x_ > 0 Returns 1
* _x_ < 0 Returns -1
* _x_ = 0 Returns 0

### Parameters:
* **double** _x_ : The number to get it's sign

***

## Max(**double** _a_, **double** _b_)
Returns the larger number of the two.

### Parameters:
* **double** _a_ : The first number to compare
* **double** _b_ : The second number to compare

***

## Min(**double** _a_, **double** _b_)
Returns the smaller number of the two.

### Parameters:
* **double** _a_ : The first number to compare
* **double** _b_ : The second number to compare

***

## AGM(**double** _x_, **double** _y_)
Returns the Arithmetic–Geometric Mean.

### Parameters:
* **double** _x_ : The first number to use for the computation
* **double** _y_ : The second number to use for the computation

***

## Round(**double** _x_)
Returns the number rounded.

### Parameters:
* **double** _x_ : The number to round

***

## Ceiling(**double** _x_)
Returns the number rounded up.

### Parameters:
* **double** _x_ : The number to round

***

## Floor(**double** _x_)
Returns the number rounded down.

### Parameters:
* **double** _x_ : The number to round

***

## Absolute(**double** _x_)
Returns the absolute value of the given number.

### Parameters:
* **double** _x_ : The number to get the absolute value of

***
## IsPowerOfTwo(**ulong** _x_)
Returns a boolean that determines if the given number is a power of two.

### Parameters:
* **ulong** _x_ : The number to test

***

## NextGreaterPowerOfTwo(**int** _x_)
Returns the next greater power of two. If the _x_ is already a power of two, returns _x_.

### Parameters:
* **int** _x_ : The number to get it's next greater power of two

***

## SquareRoot(**double** _a_)
Returns the square root of _a_. Faster then NthRoot.

### Parameters:
* **double** _a_ : The number to get it's square root

***

## NthRoot(**double** _a_, **double** _n_)
Returns the _n_-th root of _a_. 

### Parameters:
* **double** _a_ : The number to get it's _n_-th root
* **double** _n_ : The degree of the root

***

## IntPower(**double** _b_, **int** _n_)
Returns _b_ to the _n_ power

### Parameters:
* **double** _b_ : The number to raise to the _n_ power
* **double** _n_ : The power to raise _b_ to

***

## IntPower(**Complex** _b_, **int** _n_)
Returns _b_ to the _n_ power

### Parameters:
* **double** _b_ : The complex number to raise to the _n_ power
* **double** _n_ : The power to raise _b_ to