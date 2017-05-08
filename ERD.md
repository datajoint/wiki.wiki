ERD stands for entity relationship diagram.  Objects of type `dj.ERD` allow visualizing portions of the data pipeline in graphical form.  Tables are depicted as nodes and foreign keys as directed edges between them.  
The `draw` method plots the graph.

## Initializing with a single table
A `dj.ERD` object can be initialized with a single table.
```matlab
% matlab
draw(dj.ERD(seq.Genome))
```

```python
# python
dj.ERD(seq.Genome()).draw()
```

This make for a boring graph since it only has one node and no edges.

## Adding ERDs together
However two graphs can be added, resulting in new graph containing the union of the sets of nodes from the two original graphs. The corresponding foreign keys will be automatically 

```matlab
% matlab
draw(dj.ERD(seq.Genome) + dj.ERD(seq.Species))
```
```python
(dj.ERD(seq.Genome()) + dj.ERD(seq.Species())).draw()
```



## Plotting the 