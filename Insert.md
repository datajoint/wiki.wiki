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
In Python, there is a separate method, `insert1` to insert one tuple and `insert` for inserting any number of tuples. 
```python
lab.Person().insert1(
       dict(username='alice', 
            first_name='Alice', 
            last_name='Cooper'))
```