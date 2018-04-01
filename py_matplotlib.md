# matplotlib

* simple line chart
```python
import matplotlib.pyplot as plt

x = [1,2,3]
y = [3,10,4]

x2 = [1,2,3]
y2 = [10,14,12]

plt.plot(x, y, label="first")
plt.plot(x2, y2, label="second")

plt.xlabel('test x axis')
plt.ylabel('test y axis')
plt.title('test graph\nNext Line') 
plt.legend()

plt.show()
```

* simple bar chart
```python
import matplotlib.pyplot as plt


x = [2, 4, 6, 8, 10]
y = [1, 4, 6, 3, 2]

x2 = [1, 3, 5, 7, 9]
y2 = [3, 5, 2, 6, 1]

plt.bar(x, y, label="bar 1", color='r')
plt.bar(x2, y2, label="bar 2", color='c')

plt.xlabel('test x axis')
plt.ylabel('test y axis')
plt.title('test graph\nNext Line')
plt.legend()

plt.show()
```

* histogram to show distribution
```python
import matplotlib.pyplot as plt


population_ages = [22, 55, 32, 35, 54, 45, 39, 104, 95, 55, 87, 55, 65, 55, 112, 1, 5, 8]

bins = [0, 10, 20, 30, 40, 50, 60, 70, 80, 90, 130]

plt.hist(population_ages, bins, histtype='bar', rwidth=0.8)

plt.xlabel('test x axis')
plt.ylabel('test y axis')
plt.title('test graph\nNext Line')
plt.legend()

plt.show()
```

* scatter plot
``python
import matplotlib.pyplot as plt

x = [1,2,3,4,5,6,7,8]
y = [6,3,2,32,64,5,4,2]

x2 = [6,3,2,32,64,5,4,2]
y2 = [1,2,3,4,5,6,7,8]


plt.scatter(x, y, label='scatter', color='r', marker= '*')
plt.scatter(x2, y2, label='no-scatter', color='k', marker= 'x')

plt.xlabel('test x axis')
plt.ylabel('test y axis')
plt.title('test graph\nNext Line')
plt.legend()

plt.show()
```

* stack plot
```python
import matplotlib.pyplot as plt

days = [1, 2, 3, 4, 5]

sleeping = [7,8,6,7,8]
eating = [2,3,2,3,1]
working = [8,4,8,9,7]
playing = [2,3,1,3,5]

#artificially add legend, since stackplot does not have them
plt.plot([], [], color='k', label='sleeping', linewidth=5)
plt.plot([], [], color='m', label='eating')
plt.plot([], [], color='r', label='working')
plt.plot([], [], color='C', label='playing')

plt.stackplot(days, sleeping, eating, working, playing, colors = ['k','m','r','c'])

plt.xlabel('test x axis')
plt.ylabel('test y axis')
plt.title('test graph\nNext Line')
plt.legend()

plt.show()
```

* pie chart
```python
import matplotlib.pyplot as plt

slices = [7,2,2,13]
activities = ['sleeping','eating','working','playing']
clr = ['b','m','r','c']

plt.pie(slices, 
	labels=activities, 
	colors=clr, 
	startangle=90, 
	shadow=True, 
	explode=(0,0.1,0,0),
	autopct='%1.1f%%' )

plt.title('test graph\nNext Line')

plt.show()
```

* loading data using csv
```python
import matplotlib.pyplot as plt
import csv

x = []
y = []

with open('./test.csv', 'r') as csvfile:
	plots = csv.reader(csvfile, delimiter=',')
	for row in plots:
		x.append(int(row[0]))
		y.append(int(row[1]))

plt.plot(x, y, label="from csv")



plt.xlabel('test x axis')
plt.ylabel('test y axis')
plt.title('test graph\nNext Line')
plt.legend()

plt.show()
```

* loading data using numpy
```python

import matplotlib.pyplot as plt
import numpy as np

x, y = np.loadtxt('./test.csv', delimiter=',', unpack=True)
plt.plot(x, y, label='using numpy')

plt.xlabel('test x axis')
plt.ylabel('test y axis')
plt.title('test graph\nNext Line')
plt.legend()

plt.show()
```

* convert unix time
```python
import datetime as dt
import time

current = time.time()
dateconv = np.vectorize(dt.datetime.fromtimestamp)
date = dateconv(current)

print(date)
```
