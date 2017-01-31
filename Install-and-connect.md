## MATLAB 



## Python
DataJoint is implemented for Python 3.4+.  You may install it from [PyPI](https://pypi.python.org/pypi/datajoint):

```
pip3 install datajoint
```

The next thing you need to do is to configure the connection.  You can do so by using the module's `config` object.

```python
In [1]: import datajoint as dj
DataJoint 0.4.9 (February 1, 2017)
No configuration found. Use dj.config to configure and save the configuration. 
```

You may now set the database credentials:
```python
In [2]: dj.config['database.host'] = "alicelab.datajoint.io"
In [3]: dj.config['database.user'] = "alice"
In [4]: dj.config['database.password'] = "haha not my real password"
```
You may save the configuration in the local work directory with `dj.config.save_local()` or for all your projects in `dj.config.save_global()`.

You may leave the user or the password as `None`, in which case you will be prompted to enter them for each connection.

Note that the system environment variables `DJ_HOST`, `DJ_USER`, and `DJ_PASS` will overwrite the settings in the config file.  You can use them to set the connection credentials instead of config files.

You are set!