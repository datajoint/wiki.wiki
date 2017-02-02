Data queries in DataJoint comprise two distinct steps:

1. Construct the relation `rel` to contain the required data -- described in [[Query basics]] and [[Operators]].
2. Fetch the data into the workspace of the host language -- described in this section.

---

# MATLAB
## Entire relation
The following command retrieves all data from the relation in the form of a column array of type [`struct`](https://www.mathworks.com/help/matlab/ref/struct.html).

```matlab
data = rel.fetch('*');
```

## As separate variables 
...
## Primary key values
...

----

# Python
## Entire relation
The following statement retrieves the entire relation as a [`numpy.recarray`](https://docs.scipy.org/doc/numpy/reference/generated/numpy.recarray.html)

```python
data = rel.fetch()
```

To retrieve the data as a list of `dict`:
```python
data = rel.fetch.as_dict()
```

Furthermore, the `fetch` object can be used as a generator for loops:
```python
for row in rel.fetch:
   # row is a dict
```



## As separate variables 
...
## Primary key values
...
