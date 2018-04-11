# [Intro to Pandas](https://www.youtube.com/watch?v=dye7rDktJ2E)

* `import pandas as pd`
* load csv `df = pd.read_csv('./PWD/file,csv', delimiter="\t")`

> view data
* first few lines `df.head()` `df.head(10)`
* type of data `type(df)`
* number of rows and and columns `df.shape`
* information about data `df.info()`
* data description `df.description()`
* get column --> `var = df['columnName']`  `var = df.column`
* multiple columns  `df[ ['column1', 'column2', 'column3] ].head()`
