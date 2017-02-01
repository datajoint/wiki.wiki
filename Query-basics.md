All queries have the form `rel.fetch()` where `rel` is a relation object and `fetch` is one of several fetching methods.

In the simplest case, `rel` is a base relation.

For example, using the `experiment.Session` class defined earlier, we can fetch all the data from it as follows:

```matlab
% matlab
rel = experiment.Session;
data = rel.fetch('*');
```

```python
# python
rel = experiment.Session()
data = rel.fetch()
```

