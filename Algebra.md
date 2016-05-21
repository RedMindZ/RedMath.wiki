This class is meant to handle anything to do with real numbers.
It handles the simpler functions of mathematics e.g. Power, Root, Log, Floor, etc.

# Power(**double** _b_, **double** _x_)
Returns _b_ raised to the _x_ power.

### Parameters:
* **double** _b_ : The base of the power
* **double** _x_ : The power to raise _b_ to

***

# Factorial(**uint** _x_)
Returns the factorial of _x_.

### Parameters:
* **uint** _x_ : The value to get the factorial of

***

# Exponent(**double** _x_)
Returns _e_ raised to the _x_ power.

### Parameters:
* **double** _x_ : The power to raise _e_ to

***

# Exponent(**Complex** _z_)
Returns _e_ raised to the complex _z_ power.

### Parameters:
* **double** _z_ : The complex power to raise _e_ to

***

# IntExponent(**int** _x_)
Returns _e_ raised to the _x_ power. Faster then calculating the real exponent - Meant to be used in highly optimised environments.

### Parameters:
* **int** _x_ : The integer power to raise _e_ to

***

# NaturalLogarithm(**double** _x_)
Returns the natural logarithem of _x_ (ln(_x_)).

### Parameters:
* **double** _x_ : The value to solve the natural logarithem for

***

# Sign(**double** _x_)
Returns the sign of _x_ :
* _x_ > 0 Returns 1
* _x_ < 0 Returns -1
* _x_ = 0 Returns 0

### Parameters:
* **double** _x_ : The number to get it's sign

***