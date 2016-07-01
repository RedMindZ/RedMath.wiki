>###**Namespace**: RedMath.LinearAlgebra

The Matrix class represent a matrix. It allows for operations between matrices.  
For more info about matrices: https://en.wikipedia.org/wiki/Matrix_(mathematics)

# **Constructors**:

## Matrix()
Creates a 1-by-1 identity matrix

### Example
`Matrix m = new Matrix()`  
The resulting matrix is:  

||
|---|
|1|

***

## Matrix(int _rows_, int _cols_)
Creates a matrix with _rows_ rows and _cols_ columns

### Example
`Matrix m = new Matrix(1, 2)`  
The resulting matrix is:  

|||
|---|---|
|0|0|

***

## Matrix(double[,] _data_)
Creates a matrix from the specified 2-dimensional array

### Example
`Matrix m = new Matrix(new double[,] { { 1, 2 } { 3, 4 } })`  
The resulting matrix is:  

|||
|---|---|
|1|2|
|3|4|

It is recommended that you will call this constructor using the following syntax:  
```c#
Matrix m = new Matrix  
(  
    new double[,]  
    {  
        { 1, 2 },  
        { 3, 4 },  
    }  
);