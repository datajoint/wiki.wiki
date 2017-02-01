All queries have the form `rel.fetch()` where `rel` is a relation object and `fetch` is one of several fetching methods.

## Fetching all data from a relation
In the simplest case, `rel` is a base relation. For example, using the `experiment.Session` class defined earlier, we can fetch all the data from it as follows:

```matlab
% matlab
rel = experiment.Session;
data = rel.fetch('*');
```
Then `data` will contain a struct array with all the data. 

```python
# python
rel = experiment.Session()
data = rel.fetch()
```
Then `data` will be a [`numpy.recarray`](https://docs.scipy.org/doc/numpy/reference/generated/numpy.recarray.html). To retrieve into a list of `dict`s, the `as_dict` modifier may be applied:
```python
data = rel.fetch.as_dict()
```

In more complex cases, `rel` may be an expression using relational operators, which are discussed in [[Operators]].

For example, the following code retrieves all information about experiments and scans for mouse 102:
```matlab
% matlab
rel = experiment.Session * experiment.Scan & 'animal_id = 102';
data = rel.fetch('*');
```
```python
# python
rel = experiment.Session() * experiment.Scan() & 'animal_id = 102'
data = rel.fetch()
```

## Fetching the primary key
The primary key values are often used to iterate through the data or to reference datasets.
...

## Fetching into separate variables
...
