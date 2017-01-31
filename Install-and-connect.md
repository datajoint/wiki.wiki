## MATLAB 



## Python
DataJoint is implemented for Python 3.4+.  You may install it from [PyPI](https://pypi.python.org/pypi/datajoint):

```
pip3 install datajoint
```

When importing for the first time, datajoint will prompt that there is no configuration file:

```python
In [1]: import datajoint as dj
DataJoint 0.4.9 (February 1, 2017)
Cannot find configuration settings. Using default configuration. 
To create a configuration file, use datajoint.config.save_local() or datajoint.config.save_global()
You may also specify the environment variables DJ_USER, DJ_HOST, DJ_PASS with log-in credentials.
```

To save the configuration file in the local work folder,
```
In [2]: dj.config.save_local()  
Saving /home/alice/experiment/dj_local_conf.json
```

If you use the same configuration for all your projects, save the global settings:
```
In [2]: dj.config.save_global()  
Saving /home/alice/.dj_config.json
```

Edit the configuration file to specify the connection credentials: host, port, user, password.
```
{
    "database.host": "alicelab.datajoint.io",
    "database.port": 3306,
    "database.user": "alice",
    "database.password": "not my real password haha",
    "database.reconnect": false,
    "connection.init_function": null,
    "safemode": true,
    "loglevel": "INFO",
    "display.width": 14,
    "display.limit": 7
}
```
You may leave the user or the password as `null`, in which case you will be prompted to enter them each time you attempt to connect.

Restart the python kernel to reimport datajoint:
```python3
In [1]: import datajoint
DataJoint 0.4.9 (February 1, 2017)
Loading local settings from dj_local_conf.json
```

You are set!
