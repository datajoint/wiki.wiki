Data queries in DataJoint comprise two distinct steps:

1. Construct the relation `rel` to contain the required data  
2. Fetch the data into the workspace of the host language

Thus all data queries have the form `rel.fetch()` where `fetch` is one of several variants of fetch methods described in this section.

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
The following statement retrieves the entire relation in the form [`numpy.recarray`](https://docs.scipy.org/doc/numpy/reference/generated/numpy.recarray.html)

```python
data = rel.fetch()
```

To retrieve the data as a list of `dict`s:
```python
data = rel.fetch.as_dict()
```

## As separate variables 
...
## Primary key values
...
