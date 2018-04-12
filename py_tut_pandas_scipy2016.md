#[time series - python intermediate](https://www.youtube.com/watch?v=JNfxr4BQrLk)

* What's special about timeseries?
  * speech recognition
  * it is everywhere

## Pandas basic
* uses dataframe to put data in easy to use format
* SQL like - relational
* fast read right from storage
     
* **dataframe** --> many ways to create
  * dataframe from dictionary     
`df = pd.DataFrame( {'phone': ['123-1234', '321-4321', '321-4321'],'age': [12, 13, 14] }, 'index' = [name1, name2, name3] )`
  * dataframe from numpy array: 
    * index --> row name 
    * columns --> column name     
`df = pd.DataFrame(np.random.random(6,4), index=[index1, index2, index3, index4,index5,index6], columns=list('ABCD'))`
  * many more
     
* **series** --> 1D set of data with an index
  * `s = pd.Series([1,2,3,np.nan,6,7])`
  * adding index later --> ` s.index = ['a','b','c','d','e']`
  * finding missing data `a.isnull()`

* **plotting**
  * `s.plot()`  `df.plot()`

* see portion of data in dataframe or series --> where in sql??
  * `s[s.index > 'c']`
  * `s[s.isnull() == False]`

* get column
  * `df.columnName`
  * `df[columnName]`

* select by label
  * `df.loc[index1]`
  * `df.loc[index1, [col1, col2] ]`

* select by label location
  * `df.iloc[1,2]`


* summarize
  * mean --> `df.age.mean()`
  * max --> `df.age.max()`
  * min --> `df.age.min()`

* add data to dataframe
  * `df[columnName] = [value1, value2, value3]`
  * `df[df[columnName]] == df[columnName].max() `

* aggregation
  * mean of grades by age --> `df.groupby('age').'grade'.mean()`

* categorize in bins --> grade 70s in one bin, 80s in anothers 
```python
bins = np.linspace(70, 100, 3)
df.groupby(np.digitize(df.grades, bins)).age.mean()	
```

* applying function
  * lambda --> `f = lambda x: x + 1`
  * increase everyones age by one`df.age.apply(lambda age: age + 1) `

* build in method
  * `mean()` 
  * count rows --> `count()` 
  * correlation between columns `corr()`
  * cummulative max --> `cummax()`


## dealing with time
  * generate sequences of fixed frequency dates and time span
  * conform or convert time series to particular frequency
    * experiment was done every 45 min but want to calculate every 90 min
  * compute relative dates based on various non-standard time increments
    * eg 5 business days before last day of year
    * roll dates backward or forward

* generate series of times --> start date and number of periods
  * `pd.date_range('2017 Jul 15 10:15', periods = 10, freq = 'M')`
    * give end of month not 15th 
    * coz pandas 'M' goes by end of month
    * month start --> `freq = 'MS'`
    * preserves 10:15 time but month is a month, either start of the month or end of the month
    * `freq='H' || 'D' || 'B'` --> hour, days, business days














