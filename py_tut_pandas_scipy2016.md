# [time series - python intermediate](https://www.youtube.com/watch?v=JNfxr4BQrLk)


 * [basic](https://github.com/ayushmaskey/ayushmaskey.github.io/blob/master/jupyter/panda1_basics.ipynb)

* **aggregation**
  * mean of grades by age --> `df.groupby('age').'grade'.mean()`
* categorize in bins --> grade 70s in one bin, 80s in anothers 
```python
bins = np.linspace(70, 100, 3)
df.groupby(np.digitize(df.grades, bins)).age.mean()	
```

* **function**
  * lambda --> `f = lambda x: x + 1`
  * increase everyones age by one`df.age.apply(lambda age: age + 1) `

* **build-in method**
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

* generate series of times 
  1.  start date and number of periods and freq
    * `pd.date_range('2017 Jul 15 10:15', periods = 10, freq = 'M')`
      * give end of month not 15th 
      * coz pandas 'M' goes by end of month
      * month start --> `freq = 'MS'`
      * preserves 10:15 time but month is a month, either start of the month or end of the month
      * `freq='H' || 'D' || 'B'` --> hour, days, business days
  2. or start, end and freq













