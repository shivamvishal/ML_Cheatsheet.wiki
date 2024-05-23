imports
```python
from sklearn.tree import DecisionTreeRegressor
from sklearn.metrics import mean_absolute_error
from sklearn.model_selection import train_test_split
```

data split
```python
from sklearn.model_selection import train_test_split

train_X, val_X, train_y, val_y = train_test_split(X, y, random_state = 1)
```

model definition
```python
from sklearn.tree import DecisionTreeRegressor

model = DecisionTreeRegressor(random_state=1)     # defining model
model.fit(train_X, train_y)                       # fitting/training model
predictions = model.predict(val_X)                # prediction
```

model evaluation
```python
from sklearn.metrics import mean_absolute_error

mae = mean_absolute_error(val_y, predictions)
```

# Models

DecisionTreeRegressor
```python
from sklearn.tree import DecisionTreeRegressor

DecisionTreeRegressor(max_leaf_nodes=max_leaf_nodes, random_state=0)
```

RandomForestClassifier
```python
from sklearn.ensemble import RandomForestClassifier

model = RandomForestClassifier(n_estimators=100, max_depth=5, random_state=1)
```


