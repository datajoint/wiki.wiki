

# Fetching in MATLAB
## Entire relation
The following command retrieves all data from the relation in the form of a column array of type [`struct`](https://www.mathworks.com/help/matlab/ref/struct.html).
```matlab
% matlab
data = rel.fetch('*');
```

## As separate variables 
...
## Primary key values
...

# Fetching in Python
## Entire relation
The following statement retrieves the entire relation in the form [`numpy.recarray`](https://docs.scipy.org/doc/numpy/reference/generated/numpy.recarray.html)
```python
# python
data = rel.fetch()
```
To retrieve the data as a list of `dict`s:
```python
# python
data = rel.fetch.as_dict()
```

## As separate variables 
...
## Primary key values
...
