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

## Code execution

Once the connection is opened, you can execute python code remotly, either as string or file path, with or without arguments.

```python
# Create the connection
with upyre.PythonRemoteConnection(config) as conn:

    # This execute simple multiline python statement OR file
    result = conn.execute_python_command("unreal.log('Hello')\nunreal.log('World ?')", exec_type=upyre.ExecTypes.EXECUTE_FILE, raise_exc=True)
    print(result)

    # Example with a file path
    result_file = conn.execute_python_command(f"{PROJECT_FOLDER}/Content/Blueprints/test_pyfile_ue.py", exec_type=upyre.ExecTypes.EXECUTE_FILE)
    print(result_file)

    # Example with a file path and arguments
    result_file = conn.execute_python_command(f"{PROJECT_FOLDER}/Content/Blueprints/test_pyfile_ue.py hello world", exec_type=upyre.ExecTypes.EXECUTE_FILE)
    print(result_file)
    # Here the two arguments "hello" and "world" will be sent to the file before execution. And can be accessed with sys.argv list (the first entry being the file path).
    # >>> From cmd arguments: hello world.

    # You can also evalurate a single line statement and get the result back
    result_statement = conn.execute_python_command("1 + 2", exec_type=upyre.ExecTypes.EVALUATE_STATEMENT)
    print(result_statement.result) # This print 3


```

## Helpers and template

The module can construct python code with the help of [jinja2](https://jinja.palletsprojects.com/en/2.10.x/) templates. This allows to create more complex code, and to easily send variables, without the need to have everything set on Unreal side.

You can see few example of it with the helpers in place in the module, such as:

Logging:
```python
# Print out some logs.
conn.log("I'm a message.")
conn.log_warning("Uho, I'm a warning...")
conn.log_error("Oh bummer I'm an error !!!")
# ---> In Unreal: Will print the logs in the "Output log" tab.
```

Or executing editor utility bp function or setting parameter on them:
```python
# Set a property of a utility BP.
conn.set_bp_property("/Game/Blueprints/BPU_TestUtils.BPU_TestUtils_C", properties={"VarToChange":True})

# Run utility BP functions.
conn.execute_bp_method("/Game/Blueprints/BPU_TestUtils.BPU_TestUtils_C", "SimplePrint")
conn.execute_bp_method("/Game/Blueprints/BPU_TestUtils.BPU_TestUtils_C", "PrintWithArg", args=("Hello", 5), raise_exc=True)
```
The templates used for those helpers can be found in 📁upyrc\re_templates folder.

You can execute your own template file with this method:

```python
# Execute custom template.
conn.execute_template_file(f"{PROJECT_FOLDER}/Content/Blueprints/test_template.jinja", template_kwargs={"msg":"Hello !"})
# ---> In Unreal: Will print "Im printed from a custom template ! Hello ! End of template" in the "Output log" tab.
```

More info on this method:
```python
    def execute_template_file(self, file_path: Union[Path, str], template_kwargs: dict={},
                              search_paths: List[Union[Path, str]]=[],
                              timeout: float=5.0, raise_exc=True) -> PythonCommandResult:
        ''' Render and execute a given .jinja template file.
            An optionnal list of search paths can be given, to find other inherited templates.
        '''
```

## JSON pipe data exchange

![image](https://github.com/user-attachments/assets/5233a70c-ddd2-4407-a462-fd57b7acf557)

