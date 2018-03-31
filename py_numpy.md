# [numpy](http://www.numpy.org/)

 * [numpy tutorial](https://docs.scipy.org/doc/numpy-dev/user/quickstart.html)
 * [basics](#basics)
 * [array creation](#array-creation)
 * [printing arrays](#printing-arrays)
 * [basic operations](#basic-operations)
 * [universal functions](#universal-functions)
 * [indexing slicing iterating](#indexing-slicing-iterating)
 * [shape manipulation](#shape-manipulation)
 * [stacking together different arrays](#stacking-together-different-arrays)
 * [splitting array](#splitting-array)
 * [copies and views](#copies-and-views)

## basics
* objective: homogeneous multidimensional array
* table of elements usually numbers, all of same type, indexed by a tuple of positive integer
* numpy dimension: axes
* number of axes: rank
   * eg. 3D coordinate [1,2,1]
	* rank = 1 (only one axis)
	* axis length = 3
   * [ [1., 0., 0.], [0., 1., 2.] ]
	* rank = 2
	* first dimension (axis) = 2
	* second dimension (axis) = 3

* numpy array: ndarray --> numpy.array != array.array
* ndarray attributes
   * `ndarray.ndim` : number of axes (dimension) of the array. referred to as rank
   * `ndarray.shape` : dimensions of array. tuples of integers indicating the size of array in each dimension. matrix with n rows and m columns, shape is (n,m)
   * `ndarray.size` : number of elements in array. product of elements of shape n*m
   * `ndarray,dtype` : type of elements in the array
   * `ndarray,itemsize` : size of bytes of each element of array
   * `ndarray.data` : buffer containing the actual element of array. not used, instead use array index

```python

>>> import numpy
>>> import numpy as np
>>> a = np.arange(15).reshape(3,5)
>>> a
array([[ 0,  1,  2,  3,  4],
       [ 5,  6,  7,  8,  9],
       [10, 11, 12, 13, 14]])
>>> a.shape
(3, 5)
>>> a.ndim
2
>>> a.dtype.name
'int64'
>>> a.itemsize
8
>>> a.size
15
>>> type(a)
<class 'numpy.ndarray'>
>>> b = np.array([6., 7., 8])
>>> type(b)
<class 'numpy.ndarray'>
>>> b.ndim
1
>>> shape
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'shape' is not defined
>>> b.shape
(3,)
>>> b.dtype
dtype('float64')
>>> b.dtype.name
'float64'

```

## array creation
several ways to create arrays. 

1. python list or tuple using array function. type of resulting array is deduced from type of elements in sequence
> use list not numbers
```python
>>> b = np.array([6., 7., 8.])
>>> b = np.array(6., 7., 8.)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: only 2 non-keyword arguments accepted
>>> 
```

* array transforms sequences of sequences into 2D arrays
* sequences of sequences of sequences to 3D array

> specifing type of array
```python
>>> c = np.array([(1.5,2,3), (4,5,6)], dtype=complex)
>>> c
array([[ 1.5+0.j,  2.0+0.j,  3.0+0.j],
       [ 4.0+0.j,  5.0+0.j,  6.0+0.j]])
```

* create array with placeholder
* array expanding is expensive
* default type is float64 but it can be specified during array creation

```python
>>> d = np.zeros( (3, 4 ) )
>>> d
array([[ 0.,  0.,  0.,  0.],
       [ 0.,  0.,  0.,  0.],
       [ 0.,  0.,  0.,  0.]])
>>> d.dtype
dtype('float64')
>>> np.ones( (2,3,4), dtype=np.int16 )
array([[[1, 1, 1, 1],
        [1, 1, 1, 1],
        [1, 1, 1, 1]],

       [[1, 1, 1, 1],
        [1, 1, 1, 1],
        [1, 1, 1, 1]]], dtype=int16)
>>> 
```

* creating array with sequence of numbers
* start, end and difference between
```python
>>> e = np.arange( 10, 30, 5)
>>> e
array([10, 15, 20, 25])
>>> e = np.arange( 0, 2, 0.3)
>>> e
array([ 0. ,  0.3,  0.6,  0.9,  1.2,  1.5,  1.8])
```

* for floating point better option is linspace
* start, end, total between (inclusive start and end)

```python
>>> e = np.linspace(0,2,9)
>>> e
array([ 0.  ,  0.25,  0.5 ,  0.75,  1.  ,  1.25,  1.5 ,  1.75,  2.  ])
```

* useful to evaluate function at lot of pointa
```python
>>> x = np.linspace( 0, 2*pi, 10)
>>> x
array([ 0.        ,  0.6981317 ,  1.3962634 ,  2.0943951 ,  2.7925268 ,
        3.4906585 ,  4.1887902 ,  4.88692191,  5.58505361,  6.28318531])
>>> f = np.sin(x)
>>> f
array([  0.00000000e+00,   6.42787610e-01,   9.84807753e-01,
         8.66025404e-01,   3.42020143e-01,  -3.42020143e-01,
        -8.66025404e-01,  -9.84807753e-01,  -6.42787610e-01,
        -2.44929360e-16])
```

## printing arrays

* 1D array printer as rows
```python
>>> a = np.arange(6)
>>> print(a)
[0 1 2 3 4 5]
```

* 2D array and 3d printed as matrices
* last axis - printed left to right (3 in 2D below)
* second to last - printed top to buttom ( 4 in 2D)
* all other printed top to buttom with each slice separated by empty line (2 in 3D array)

```python
>>> b = np.arange(12).reshape(4,3)
>>> print(b)
[[ 0  1  2]
 [ 3  4  5]
 [ 6  7  8]
 [ 9 10 11]]
>>>
>>> 
>>> c = np.arange(24).reshape(2, 3, 4)
>>> print(c)
[[[ 0  1  2  3]
  [ 4  5  6  7]
  [ 8  9 10 11]]

 [[12 13 14 15]
  [16 17 18 19]
  [20 21 22 23]]]
```

* if array to too large to be print, central part is skipped
```python
>>> print(np.arange(100000))
[    0     1     2 ..., 99997 99998 99999]
>>> 
>>> 
>>> print(np.arange(10000).reshape(100,100) )
[[   0    1    2 ...,   97   98   99]
 [ 100  101  102 ...,  197  198  199]
 [ 200  201  202 ...,  297  298  299]
 ..., 
 [9700 9701 9702 ..., 9797 9798 9799]
 [9800 9801 9802 ..., 9897 9898 9899]
 [9900 9901 9902 ..., 9997 9998 9999]]
>>> 
```

## basic operations
* arithmetic oprators on array apply elementwise
```python
>>> a = np.array( [20, 30, 40, 50])
>>> b = np.arange(4)
>>> b
array([0, 1, 2, 3])
>>>
>>> c = a-b
>>> c
array([20, 29, 38, 47])
>>> 
>>> b**2
array([0, 1, 4, 9])
>>> 
>>> 10 * np.sin(a)
array([ 9.12945251, -9.88031624,  7.4511316 , -2.62374854])
>>> 
>>> a<35
array([ True,  True, False, False], dtype=bool)
>>> 
```

* product '*' operates elementwise
* matrix product can be performed by dot function
```python
>>> A = np.array( [ [1, 1], [0, 1] ] )
>>> B = np.array( [ [2, 0], [3, 4] ] )
>>> 
>>> A
array([[1, 1],
       [0, 1]])
>>> B
array([[2, 0],
       [3, 4]])
>>> 
>>> 
>>> A*B
array([[2, 0],
       [0, 4]])
>>> 
>>> A.dot(B)
array([[5, 4],
       [3, 4]])
>>> 
>>> np.dot(A,B)
array([[5, 4],
       [3, 4]])
>>> 
```
* if the array type are different, opertions upcasts to more general or precise one
* dtype.float64 + dtype.int32 = dtype.float64


* built-in operations `sum, min, max`

```python
>>> a = np.random.random((2,3))
>>> a
array([[ 0.53961531,  0.27316205,  0.5926516 ],
       [ 0.28693339,  0.64192558,  0.77861646]])
>>> a.sum()
3.1129043989256542
>>> a.max()
0.77861645888298481
>>> a.min()
0.27316205348033751
>>> 
```

* applied as list of numbers, regardless of shape
* cumsum = cummulative sum along each row
```python
>>> b = np.arange(12).reshape(3,4)
>>> b
array([[ 0,  1,  2,  3],
       [ 4,  5,  6,  7],
       [ 8,  9, 10, 11]])
>>> b.sum(axis=0)
array([12, 15, 18, 21])
>>> b.sum()
66
>>> b.sum(axis=1)
array([ 6, 22, 38])
>>> 
>>> b.min(axis=1)
array([0, 4, 8])
>>> b.cumsum(axis=1)
array([[ 0,  1,  3,  6],
       [ 4,  9, 15, 22],
       [ 8, 17, 27, 38]])
>>> 

```

## universal functions

```python
>>> B = np.arange(3)
>>> B
array([0, 1, 2])
>>> np.exp(B)
array([ 1.        ,  2.71828183,  7.3890561 ])
>>> 
```
 * np.sqrt(B), np.add(), mean, std .... many more

## indexing slicing iterating

* 1D array same ad python list
```python
>>> a = np.arange(10) ** 3
>>> a
array([  0,   1,   8,  27,  64, 125, 216, 343, 512, 729])
>>> #2 inclusive, 5 exclusive
>>> a[2:5]
array([ 8, 27, 64])
>>> #from 0 to 6 change every 2nd element to -1000
>>> a[:6:2] = -1000
>>> a
array([-1000,     1, -1000,    27, -1000,   125,   216,   343,   512,   729])
>>> #reverse a
>>> a[: : -1]
array([  729,   512,   343,   216,   125, -1000,    27, -1000,     1, -1000])
>>> for i in a:
...     print(i**(1/3.))
... 
__main__:2: RuntimeWarning: invalid value encountered in power
nan
1.0
nan
3.0
nan
5.0
6.0
7.0
8.0
9.0
>>> 
```

* multidimential arrays can have one index per axis
```python
>>> def f(x,y):
...     return 10*x + y
... 
>>> b = np.fromfunction(f, (5,4), dtype=int)
>>> b
array([[ 0,  1,  2,  3],
       [10, 11, 12, 13],
       [20, 21, 22, 23],
       [30, 31, 32, 33],
       [40, 41, 42, 43]])
>>> b[2,3]
23
>>> b[0:5, 1]
array([ 1, 11, 21, 31, 41])
>>> 
>>> b[1:3, : ]
array([[10, 11, 12, 13],
       [20, 21, 22, 23]])
>>> 
>>> b[-1]
array([40, 41, 42, 43])

```

* iteration
```python
>>> for row in b:
...     print(row)
... 
[0 1 2 3]
[10 11 12 13]
[20 21 22 23]
[30 31 32 33]
[40 41 42 43]
>>> 
```

* operation on each element
```python
>>> for element in b.flat:
...     print(element)
... 
0
1
2
3
10
11
12
13
20
21
22
23
30
31
32
33
40
41
42
43
>>> 
```
## shape manipulation

* ravel() flattens the array
* reshape() returns modified shape
* resize() modifies array itself
* T returns transposed array
```python
>>> a = np.floor(10 * np.random.random( (3,4) ) )
>>> a
array([[ 2.,  1.,  9.,  5.],
       [ 4.,  9.,  2.,  2.],
       [ 1.,  4.,  7.,  1.]])
>>> a.shape
(3, 4)
>>> 
>>> a.ravel()
array([ 2.,  1.,  9.,  5.,  4.,  9.,  2.,  2.,  1.,  4.,  7.,  1.])
>>> 
>>> a.reshape(6,2)
array([[ 2.,  1.],
       [ 9.,  5.],
       [ 4.,  9.],
       [ 2.,  2.],
       [ 1.,  4.],
       [ 7.,  1.]])
>>> 
>>> a.T
array([[ 2.,  4.,  1.],
       [ 1.,  9.,  4.],
       [ 9.,  2.,  7.],
       [ 5.,  2.,  1.]])
>>> 
>>> a.resize( (2,6) )
>>> a
array([[ 2.,  1.,  9.,  5.,  4.,  9.],
       [ 2.,  2.,  1.,  4.,  7.,  1.]])
>>>
>>> a.T.shape
(4, 3)
>>> a.shape
(3, 4)
>>> 
```

## stacking together different arrays

* vstack: vertical stack
  * for 1D array: np.column_stack
* hstack: horizontal stack
* newaxis

```python
>>> a = np.floor(10 * np.random.random( (2,2) ) )
>>> a
array([[ 3.,  3.],
       [ 8.,  3.]])
>>> b = np.floor(10 * np.random.random( (2,2) ) )
>>> b
array([[ 8.,  2.],
       [ 3.,  0.]])
>>> np.vstack( (a,b))
array([[ 3.,  3.],
       [ 8.,  3.],
       [ 8.,  2.],
       [ 3.,  0.]])
>>> np.hstack( (a,b))
array([[ 3.,  3.,  8.,  2.],
       [ 8.,  3.,  3.,  0.]])
```
## splitting array

* hsplit: split along horizontal axis
  * specify number of equally shaped arrays
  * or specify columns after which division should occur
* vsplit: split along vertical axis
```python
>>> a = np.floor( 10 * np.random.random( (2, 12) ) )
>>> a
array([[ 8.,  7.,  3.,  1.,  6.,  3.,  5.,  6.,  5.,  8.,  0.,  7.],
       [ 8.,  5.,  2.,  4.,  6.,  0.,  2.,  3.,  9.,  6.,  7.,  6.]])
>>> #split into 3 arrays 
>>> np.hsplit(a,3)
[array([[ 8.,  7.,  3.,  1.],
       [ 8.,  5.,  2.,  4.]]), 
array([[ 6.,  3.,  5.,  6.],
       [ 6.,  0.,  2.,  3.]]), 
array([[ 5.,  8.,  0.,  7.],
       [ 9.,  6.,  7.,  6.]])]
>>> # split a ater third and 4th column
>>> np.hsplit(a, (3,4) )
[array([[ 8.,  7.,  3.],
       [ 8.,  5.,  2.]]), 
array([[ 1.],
       [ 4.]]), 
array([[ 6.,  3.,  5.,  6.,  5.,  8.,  0.,  7.],
       [ 6.,  0.,  2.,  3.,  9.,  6.,  7.,  6.]])]
>>> 
```
## copies and views
































