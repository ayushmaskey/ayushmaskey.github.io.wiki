[pyData 2017 tut](https://www.youtube.com/watch?time_continue=39&v=5XGycFIe8qE)
 * [data glance](#data-glance)
 * [clean up](#clean-up)
 * [visualize](#visualize)
 * [results](#results)
 
 
* install `sudp pip3 install pandas`
* import pandas `import pandas as pd`

## data glance
* import data from csv `data =  pd.read_cvs("$path/file.csv")`
* show data 
```python
>>> data.head()
| index | timestamp | coffeesBrewed | contributor |
|------|------|------|------|
| 0 | 2018-04-07 13:28:05 | 27 | Ayush |
| 1 | 2018-04-07 19:24:05 | 30 | Ayush |

>>> data.tail(n=10)
`

* look at third row `data.loc[2]`
  * loc vs iloc vs index
* dataframe vs series
  * multiple columns all of which can be viewed as series
  * indexing on series: 
  ```python
  >>>data.coffeesBrewed[:5]
  0		27
  1		30
  2		testing
  3		NaN
  ```
* total data rows `len(data)`
* simple dataframe view: `data.describe()` 
* fixing invalid data NaN and testing
  1. drop those rows
  2. or intepolate over NaN
    * show if data has null rows `data.isnull()` or `data.coffeesBrewed.isnull()` --> True == NaN
	* show only null rows `data(data.coffeesBrewed.isnull())` 
* get type of data
  * `type(data.dtypea)`  --> pandas.core.series.Series
  * `type(data)` --> pandas.core.frame.DataFrame
  * get column types `data.dtypea` --> shows all object
  * `print(type(data.datetime))` --> row type str --> coz imported from csv

## clean up
* problems and solution
  1. timestamp --> str --> convert to datetime
    * convert type	
	    `data.timestamp = pd.to_datetime(data.timestamp)`
  2. coffeesBrewed --> some null and some string
    * convert type
	  `data.coffeesBrewed = pd.to_numeric(data.coffeesBrewed)` --> will not work
	   --> null is valid number
	   --> string 'testing' is not
	   * `pd.to_numeric(data.coffeesBrewed errors="coerce")`
	     --> dump errors and covert it to NaN
		 * `data.dtypes` --> all numeric
	* remove NaN
	  `data.dropna(inplace=True)` --> deletes rows along with index of NaN
	* then convert to int
	  * convert to float first for error handling
	  * `data.coffeesBrewed = data.coffeesBrewed.astype(int)` --> convert to int
  3. data dirty after march --> delete them --> conditional indexing
    * `data = data[data.timestamp < "2013-03-01"] ` --> `data.tail()`
* `data.describe()` --> now only describes coffeesBrewed column
  * when all column are different types --> default to first numberic value
  * `data.describe(inlcude='all')`

  
## visualize
  * plot
    * matplot lib under the hood
    * plot against index: `data.coffeesBrewed.plot()` 
	* `data.plot(x=data.timestamp, style=".-", figsize=(15,4))`
	  --> plot whole dataframe
	  --> timestamp as x-axis
	  --> anything numeric as y-axis
	  --> dot(.) where there is value, dash(-) to connect dot(.)
	  
## results
1. who are the main contributors?
  * `data.contributor.value_counts() `
  * `data.contributor.value_counts().plot(kind="bar")`  
  
2. which days had most contribution?
```python
days = data.timestamp.dt.weekday 		# 0 to 6, 0 being monday
data = data.assign(weekdays=days)		# new column weekdays

weekday_names = ["Monday", "Tuesday", .... "Sunday"]
weekday_dict = { key: weekday_names[key] for key in range(7) }

def day_of_week(idx):
	return weekday_dict[idx]

data.weekdays = data.weekdays.apply( day_of_week )		# convert 0 to monday

weekdays_count = data.groupby("weekdays").count()
weekday_count = weekday_count.loc[weekday_names]

weekday_count.coffeesBrewed.plot(kind="bar")
``` 

3. when do people consume most
* make timestamp as index
```python
data.index = data.timestamp						# make timestamp as index
data.drop(["timestamp"], axis=1, inplace=True)	# drop extra column
or
data = data.drop(["timestamp"], axis=1)			# axis = 1 means column 0 is row
```
* get value at midnights
 * one a day everyday at midnights (normalize=True)
 * add midnight to index
 * fill in data to midnight using interpolation

```python
midnights = pd.date_range(data.index[0], data.index[-1], freq="D", normalize=True )

new_index = midnights.union(data.index)		# add midnight to existing index
upsampled_data = data.reindex(new_index)

upsampled_data = upsampled_data.intepolate(method="time")		# add value using linear betweek two points
upsampled_data = upsampled_data.intepolate()					# mean between two points

daily_data = unsampled_data.resample("D").asfreq()				# get row per day
daily_data = daily_data.drop(["contributor"], axis=1)

daily_data["weekday"] = daily_data.index.weekday_name			# easier way to get weekday name

daily_data.plot()
```

* how many coffee made in a given day
```python
coffee_made = daily_data.coffee.diff().shift(-1)			# differeence between two days
data_data["coffees_made_today"] = coffees_made
```
* group by weekday
```python
coffee_by_day = daily_data.groupby("weekday").mean()

coffee_by_day = coffee_by_dayloc[weekday]
coffee_by_day.coffee_made_today.plot(kind="bar")

```

4. coffee per person
* import number of people in department per month
```python
people = pd.read_csv("$path/dept_members.csv", index_col="date", parse_dates=True )
```

* join monthly data of people with daily data of coffee 
  * outer join
```python
daily_data = daily_data.join(people, how="outer")
daily_data = daily_data.intepolate(method="nearest")

```

* coffee per person
```python
daily_data["coffees_per_person"] = daily_data.coffee_made_today /daily_data.members
```

* coffee machine broken days (date in one column, other column ok or broken)
```python
machine_staus = pd.read_csv("$path/coffee_status.csv", index_col="date" parse_dates=True )

numerical_status = machine_staus.status == "OK"					#ok to 1, rest to 0
```

* add broken to our big dataset
```python
daily_data = daily_data.join(machine_staus)						# inner join ok here
daily_data.numerical_status *= 100								# make it significant in graph, it is one and 0 right now
daily_data["numerical_status"] = daily_data.status == "OK" 		# True and False

daily_data{["status", "coffee_made_today]}.plot()				# plot two column
```

*  strong weekend effect - resample weekly
```python
weekly_data = daily_data.resample("W").mean()

weekly_data[["coffee_made_today", "numerical_status"]].plot()
```























	
