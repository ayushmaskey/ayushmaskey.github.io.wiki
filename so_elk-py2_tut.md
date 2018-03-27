# [pyelasticsearch](http://pyelasticsearch.readthedocs.io/en/latest/)

[Data Exploration - Analytics Vidhya](https://www.analyticsvidhya.com/blog/2017/05/beginners-guide-to-data-exploration-using-elastic-search-and-kibana/)

```python
import pandas as pd					# read data

train_data_path = '../folder/train_file.csv'
test_data_path = '../folder/test_file.csv'

train = pd.read_csv(train_data_path;
print(train.shape)
train.head

test = pd.read_csv(test_data_path;
print(test.shape)
test.head


from time import time
from pyelasticsearch import ElasticSearch		# load to elastic

CHUNKSIZE=100

index_name_train = "loan_prediction_train"
doc_type_train = "av-lp_train"

index_name_test = "loan_prediction_test"
doc_type_test = "av-lp_test"


def index_data(data_path, chunksize, index_name, doc_type):
  f =  open(data_path)
  csvfile = pd.read_csv(f, interator=True, chunksize=chunksize)

  es = ElasticSearch('http://localhost:9200')

  try:
    es.delete_index(index_name)
  except:
    pass

  es.create_index(index_name)

  for i, df in enumerate(csvfile):
     records = df.where(pd.notnull(df), None).T.to_dict()
     list_records = [records[it] for it in records]

     try:
       es.bulk_index(index_name, doc_type, list_records)
     except:
       print("error!! skipping chunk")
     pass


index_data(train_data_path, CHUNKSIZE, index_name_train, doc_type_train)
index_data(test_data_path, CHUNKSIZE, index_name_test, doc_type_test)
```

