* [datetime](#datetime)
* [json](#json)
* [pyperclip](#pyperclip)
* [io](#io)
* [Quandl](#quandl)
* [csv](#csv)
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

## csv
 - delimited (usually comma) separated files

### Read csv file 
```python
import csv

file_name = 'dhcp.csv'
file_path = '../data/' + file_name

with open(file_path, 'r') as csv_file:
    csv_reader = csv.reader(csv_file, delimiter=',')
    for line in csv_reader:
        print(' ^ '.join(line))

```

### Copy from one csv file to another with different delimiter
```python
import csv

file_name = 'dhcp.csv'
file_path = '../data/' + file_name

test_file_name = 'test_csv_write.csv'
test_file_path = './' + test_file_name

with open(file_path, 'r') as csv_file:
    csv_reader = csv.reader(csv_file, delimiter=',')

    with open(test_file_path, 'w') as new_file:
        csv_writer = csv.writer(new_file, delimiter= '^')

        for line in csv_reader:
            csv_writer.writerow(line)
```

### read csv file and put it in python dictionary
```python
import csv

file_name = 'dhcp.csv'
file_path = '../data/' + file_name

with open(file_path, 'r') as csv_file:
 csv_reader = csv.DictReader(csv_file, delimiter=',')

 for line in csv_reader:
     print(line['mac'])
```

### write csv file using python dict
```python
import csv

file_name = 'dhcp.csv'
file_path = '../data/' + file_name

test_file_name = 'test_csv_write.csv'
test_file_path = './' + test_file_name

with open(file_path, 'r') as csv_file:
    csv_reader = csv.DictReader(csv_file, delimiter=',')

    with open(test_file_path, 'w') as new_file:
        # field_names = ['ts', 'uid', 'id.orig_h', 'id.orig_p', 'id.resp_h', 'id.resp_p',\
        #  'mac', 'assigned_ip', 'lease_time', 'trans_id']

        field_names = ['id.orig_h', 'id.orig_p', 'id.resp_h', 'id.resp_p',\
          'mac', 'assigned_ip', 'lease_time', 'trans_id']

        csv_writer = csv.DictWriter(new_file, fieldnames=field_names, delimiter= '\t')
        csv_writer.writeheader()

        for line in csv_reader:
            del line['ts']
            del line['uid']
            csv_writer.writerow(line)
```

