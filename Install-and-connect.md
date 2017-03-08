# MATLAB 
1. Download or clone `datajoint-matlab` library from https://github.com/datajoint/datajoint-matlab to your datajoint installation path.
2. If you do not know how `startup.m` works, please read [Mathworks documentation](https://www.mathworks.com/help/matlab/ref/startup.html) and make sure that it executes at the start of your matlab session.  Then add the following lines to your `startup.m`:
```matlab
run '/home/user/datajoint/datajoint-matlab/setupDJ.m'
setenv DJ_USER alice
setenv DJ_HOST alicelab.datajoint.io
setenv DJ_PASS 'haha not my real password'
```

Here `/home/user/datajoint` is the work directory where you saved `datajoint-matlab`.  Replace it with your own installation path.  Or, if you use environment variables, update `DJ_PASS` in your environment with the new password.


The last three lines set the environment variables with the database connection information -- replace them with your own credentials.  The system environment variables may be set in system configuration files and omitted from `startup.m`. 

Verify that you have the latest version (3.0.0 or above):
```
>> dj.version

DataJoint version 3.0.0
```


# Python
DataJoint is implemented for Python 3.4+.  You may install it from [PyPI](https://pypi.python.org/pypi/datajoint):

```
pip3 install datajoint
```

Next configure the connection through datajoint's `config` object:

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

You may leave the user or the password as `None`, in which case you will be prompted to enter them manually for every session.

Note that the system environment variables `DJ_HOST`, `DJ_USER`, and `DJ_PASS` will overwrite the settings in the config file.  You can use them to set the connection credentials instead of config files.

You are set!

# Change the database password
### MATLAB
```
>> dj.setPassword('my#cool!new*psswrd')
```
Now update the `DJ_PASS` environment variable in your `startup.m` (or your environment) for subsequent MATLAB sessions.

### Python
```
>>> dj.set_password()
```
Now update 
```python
dj.config['database.password'] = 'my#cool!new*psswrd'
```
and save the configuration, as described above, in a local or global file.  Or, alternatively, update the `DJ_PASS` environment variable.