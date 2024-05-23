# Pandas
Data analysis library

```python
import pandas as pd

# read a csv
file_path = 'file.csv'
data = pd.read_csv(file_path)

# describe data
data.describe()
data.head()

# show columns
data.columns

# stats of a column
mean = data['column'].mean()
max = data['column'].max()
95_persentile = data['column'].quantile(0.95)
```

selecting column
```python
# select one column
y = data.Price

# selecting multiple columns
features = ['Rooms', 'Bathroom', 'Landsize', 'Lattitude', 'Longtitude']
X = data[features]
```

create a dataframe
```python
phoneDataSet = {
  'Phone': ['ip5', 'ip6', 'ip8', 'sms', 'xi'],
  'Phone Price': [204, 304, 404, 405, 305]
}
data = pd.DataFrame(phoneDataSet)
```

Resources  
https://github.com/Onelinerhub/onelinerhub/tree/main/python-pandas