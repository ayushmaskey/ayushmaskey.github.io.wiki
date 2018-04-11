# [pandas load and merge](https://www.youtube.com/watch?v=dye7rDktJ2E)

* `import pandas as pd`
* load csv `df = pd.read_csv('./PWD/file.csv', delimiter="\t")`
* save csv `df.to_csv('./PWD/newFile.csv  ')`
* plot in ipython notebook in line --> not new window
```python
import matplotlib.pyplot as plt
%matplotlib inline
```


* first few lines --> `df.head()` `df.head(10)`
* last few --> `df.tail()` `df.tail(8)`
* type of data --> `type(df)`
* number of rows and and columns --> `df.shape`
* information about data --> `df.info()`
* data description --> `df.description()`

> rows and columns
* columns
  * type of column --> `dt.dtypes`
  * all columns --> `df.columns`
  * get column --> `var = df['columnName']`  `var = df.column`
  * multiple columns --> `df[ ['column1', 'column2', 'column3] ].head()`
  * rename column --> `df.column = ['columnA', 'columnB', 'columnC']`
* rows
  * number of rows --> `df.shape[0]`
  * get rows by name --> `df.loc[0]`
  * get row by number --> `df.iloc[0]`
  * get by name or number --> `df.ix[0]` `df.ix[ [0, 99, 856] ] ` --> look for name first if not found then search number
* rows and columns --> `df.ix[rows, column]`
  * one column and one row --> `df.ix['0', 'continent']`
  * multipe rows and columns --> df.ix[ [1, 100, 787], ['continent', 'year' ] ]

> grouping
* grouping 
  * group by year on columnName and get mean for the year `df.groupby('year')['ColumnName].mean()`
  * group by multiple column --> `df.groupby( ['year', 'continent'] )['ColumnName].mean()`

> merge and concat
* concat
  * load 3 files
```python
  `df1 = pd.read_csv('./PWD/file1.csv', delimiter="\t")`
  `df2 = pd.read_csv('./PWD/file2.csv', delimiter="\t")`
  `df3 = pd.read_csv('./PWD/file3.csv', delimiter="\t")`
```
  * concat on row --> `pd.concat( [df1, df2, df3], axis=0 )`
    * if column name don't match, creates new column with NaN
  * concat on column --> `pd.concat( [df1, df2, df3], axis=1 )`
* merge 
  * left join `df1.merge(df2, left_on='column1', right_on='column2')`


> missing value

```python
>>>from numpy import NaN, NAN, nan
>>>pd.isnull(NaN)
True
```


* 88 and 99 are missing value as well
* change NaN and 88 and 99 to blank
`df = pd.read_csv( './PWD/file.csv', keep_default_na=False, na_values=['99','88'])`
* get null rows
`pd.isnull(df.columnName)`
* `null_rows = df.ix[ pd.isnull(df.columnName), ]`

