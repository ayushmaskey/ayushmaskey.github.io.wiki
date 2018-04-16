#pickle

* import `import pickle`
* two main methods 
  * load 
  * dump
* pickle serializes the object before saving to disk.

* [pickle examples]((https://github.com/ayushmaskey/ayushmaskey.github.io/blob/master/jupyter/pickle.ipynb)



> open file in write mode
```python
with open(fileName, 'wb') as pfile:
    pickle.dump(d, pfile)
```


> open file in append mode
```python
with open(fileName, 'ab') as pfile:
    pickle.dump(d, pfile)
```

> open file in read mode
```python
with open(fileName, 'rb') as pfile:
    e = pickle.load(pfile)
    f = pickle.load(pfile)
```
