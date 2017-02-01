DataJoint allows manipulating and previewing data in the form of *relation objects* without retrieving any of the data into the workspace of the host language.

In the simplest case, `rel` is a *base relation* representing a table in the database. 
For example, we can instantiate the `experiment.Session` base relation as
```matlab
% matlab
rel = experiment.Session;       % in Matlab the constructor does not require parentheses ()
```
```python
# matlab or python
rel = experiment.Session() 
```
More generally, `rel` may be a *derived relation* constructed as an expression using relational operators, which are discussed in [[Operators]].

For example, the following relation contains information about all experiments and scans for mouse 102:
```matlab
% matlab
rel = experiment.Session * experiment.Scan & 'animal_id = 102';
```

```python
# python or matlab
rel = experiment.Session() * experiment.Scan() & 'animal_id = 102'
```

You can preview the contents of the relation in Python, Jypiter Notebook, or MATLAB by simply display the object:
<< FIGURE >>


## Fetching all data from a relation
To "fetch" means to transfer the data represented by the relation object into the workspace of the host language.  

All queries have the form `rel.fetch()` where `rel` is a relation object and `fetch` is one of several variants of fetch methods.  


## Fetching in MATLAB
### Entire relation
The following command retrieves all data from the relation in the form of a column array of type [`struct`](https://www.mathworks.com/help/matlab/ref/struct.html).
```matlab
% matlab
data = rel.fetch('*');
```

### As separate variables 
...
### Primary key values
...

## Fetching in Python
### Entire relation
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

### As separate variables 
...
### Primary key values
...
