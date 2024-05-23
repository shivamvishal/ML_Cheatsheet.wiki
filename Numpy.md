String column as int
```python
import numpy as np

df['viz'] = np.where(df['viz'] == 'n', 0, 1)
```
```python
df['viz'] = (df['viz'] !='n').astype(int)
```