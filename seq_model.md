
# Numerical Optimization

- Nocedal & Wright's Numerical Optimization Chapter 3, 5 & 8
- https://epubs.siam.org/doi/abs/10.1137/0916069



# BFGS

- [NonConvex](https://github.com/yrlu/non-convex/blob/master/non-convex.py)
- [PyTorch-LBFGS](https://github.com/hjmshi/PyTorch-LBFGS)
- Nelder-Mead

## Logistic Regression

- BFGS, Nelder-Mead, Least-Square
- https://stackoverflow.com/questions/39421041/estimating-logistic-regression-using-bfgs-optimization-algorithm
- https://stackoverflow.com/questions/21106134/numpy-pure-functions-for-performance-caching/21106536#21106536

```
import numpy as np
from scipy.optimize import minimize
from patsy import dmatrices

from urllib.request import urlretrieve
url = 'http://www.ats.ucla.edu/stat/data/binary.csv'
urlretrieve(url, './admit_rate.csv')
data = pd.read_csv('./admit_rate.csv')

y, x = dmatrices('admit ~ gre + gpa + C(rank)', data, return_type = 'dataframe')
y = np.array(y, dtype=np.float64)
x = np.array(x, dtype=np.float64)
```

# CRF

- CRFSuite - 
- BFGS
- https://github.com/chokkan/liblbfgs
- http://acepor.github.io/2017/03/06/CRF-Python/

# CRF feature

- https://github.com/rezkaaufar/indonesian-pos-tag/tree/master
- https://stackoverflow.com/questions/58736548/how-to-use-word-embedding-as-features-for-crf-sklearn-crfsuite-model-training

# NLTK

