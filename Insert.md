The `insert` method of DataJoint table objects inserts rows of data into the table.

## MATLAB
In MATLAB, the `insert` method insert any number of tuples in the form of a structure array with field attributes corresponding to the attribute names.

For example,
```matlab
s.username = 'alice';
s.first_name = 'Alice';
s.last_name = 'Cooper';
insert(lab.Person, s)
```

For quck entry of multiple tuples, we can take advantage of MATLAB's cell array notation:
```matlab
insert(lab.Person, {
       'alice'   'Alice'   'Cooper'
       'bob'     'Bob'     'Dylan'
       'carol'   'Carol'   'Douglas'
})
```
In this case, the values must match the order of the attributes in the table. 

## Python
In Python, there is a separate method, `insert1` to insert one tuple at a time.  The tuple may have the form of a python `dict` with key names matching the attribute names in the table:
```python
lab.Person().insert1(
       dict(username='alice', 
            first_name='Alice', 
            last_name='Cooper'))
```
or it may take the form of a sequence of values in the same order as the attributes in the table
```python
lab.Person().insert1(['alice', 'Alice', 'Cooper'])
```
The inserted tuple may also take the form of a [`numpy.record`](https://docs.scipy.org/doc/numpy/reference/generated/numpy.record.html#numpy.record) (not shown here).
