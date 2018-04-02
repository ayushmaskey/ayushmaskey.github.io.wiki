* [datetime](#datetime)
* [json](#json)
* [pyperclip](#pyperclip)
* [io](#io)
* [Quandl](#quandl)
# datetime

* convert unix time
```python
import datetime as dt
import time

current = time.time()
dateconv = np.vectorize(dt.datetime.fromtimestamp)
date = dateconv(current)

print(date)
```

* convert iso8601
```python
import datetime.parser

python_datetime = dateutil.parser.parse(iso8601_date)

```

# json

## load json to python
| JSON | Python |
|______|________|
|object|dict|
|array|list|
|string|str|
|number(int)|int|
|number(real)|float|
|true|True|
|false|False|
|null|None|
|||


# [pyperclip](https://pypi.python.org/pypi/pyperclip)
```python

pyperclip.copy('Hello')	# paste anything in clipboard
pyperclip.paste()
```

# io
* user input from terminal
```python3
myname = input()
```

* reading and writing files
```python
>>>import os
>>># ubuntu - home/amaskey/Google 
>>># Windows - home\\amaskey\\Google 
>>>folder = os.path.join('home','amaskey','Google')
>>>folder
'home/amaskey/Google'
>>>files = ['file1.txt','file2.txtx','file3.txt']
>>>for fileName in files:
	os.path.join(filePath, fileName)
>>>os.getcwd()
PWD

>>>open('filename')
>>>s = set( open('~/Document.../filename').read().split() )
>>>{w for w in s if s == s[::-1] and len(s) > 3}
>>>{w for w in s if s[::-1] in s and len(s) == 5}
```

* try-except
```python
try:
  return 42/x
except ZeroDivisionError:			#if x == 0
  print('Bad Input')
```
 

# Quandl

```python
import quandl

quandl.Apiconfig.api_key = ''
```
