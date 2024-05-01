**U**nreal **PY**thon **R**emote **E**xecution

This module allows you do execute python code in Unreal, from another python process.

Code can be string, or file path. All the dependencies of the executed script must be available in Unreal environment.

## Config

The module needs to fetch few settings from the python plugin in Unreal, such as multicast group, ip etc.

![pysettings](https://github.com/cgtoolbox/UnrealRemoteControlWrapper/assets/6709327/309d233c-6cae-4400-b178-e343bf33088f)

This can be done either by creating a config object from a given .uproject path:

```python
from upyrc import upyre
PROJECT_FOLDER = "D:/Projects/UpyreTest/UnrealRemoteControlTestData"
config = upyre.RemoteExecutionConfig.from_uproject_path(f"{PROJECT_FOLDER}/UpyreTest.uproject")
```

or you can create the config object manually:
```python
config = upyre.RemoteExecutionConfig(buffer_size=0, multicast_group=(239.0.01, 6766), project_name='UpyreTest')
```

## Connection

Once the config object is created, you can open a connection, the connection needs to be closed once you're done executing the python code. This can be done either with a context-like object, or opening / closing the connection manually:

```python
with upyre.PythonRemoteConnection(config) as conn:
    ...
    # Python code execution here

conn =  upyre.PythonRemoteConnection(config)
conn.open_connection() # Connection opened with Unreal.
conn.close_connection() # Close the connection.
```

