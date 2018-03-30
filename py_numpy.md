# [numpy](http://www.numpy.org/)

 * [numpy tutorial](https://docs.scipy.org/doc/numpy-dev/user/quickstart.html)
 * [basics](#basics)
 * [array creation](#array-creation)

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














