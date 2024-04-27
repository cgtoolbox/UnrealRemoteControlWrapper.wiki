This module is a wrapper around the two ways of executing commands remotely in Unreal.

The first one upyrc (Unreal PYthon Remote Control) is a wrapper around the [Remote Control API HTTP](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/ScriptingAndAutomation/WebControl/) plugin.

![remplug](https://github.com/cgtoolbox/UnrealRemoteControlWrapper/assets/6709327/9d7d1c68-5061-4dad-a724-f3689700b5fa)

The second one, upyre (Unreal PYthon Remote Execution) is a wrapper / helper around the python "remote execution" feature, which allows you to execute python code in Unreal, from another python process, using network sockets. For instance, from another DCC which supports python ( Houdini, Maya, ... )

![pyrem](https://github.com/cgtoolbox/UnrealRemoteControlWrapper/assets/6709327/f70d29fe-2904-49b8-a57d-1a532ec9bf72)

## Config

Requires python 3.9+, with requests and Jinja2.

The script needs to have the remote API plugin installed on your Unreal project, as well as the server started, you can do that on the cmd:

```
WebControl.StartServer
WebControl.EnableServerOnStartup
```
More infos: [here](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/ScriptingAndAutomation/WebControl/QuickStart/).

By default, the script uses this port or hostname, it can be changed if needed to match the setting in Unreal.
```python
upyrc.DEFAULT_HOST = "127.0.0.1"
upyrc.DEFAULT_PORT = 30010
```

## URConnection

Base URConnection object, to prepare an object to send requests to Unreal from.
This is also the class needed to instanciate _URemoteObject.

```python
connection = URConnection()
obj_path = "/Game/Maps/TestMap.TestMap:PersistentLevel.StaticMeshActor_2"
remote_obj = connection.get_uobject(obj_path)
```

You can check if the connection is valid using ping():
```python
print("Ping: ", connection.ping())
# >>> Ping: 0:00:00.015211
```

Blueprint an be loaded as well:
```python
blueprint_path = "/Game/Maps/TestMap.TestMap:PersistentLevel.BUA_TestBlueprint_C_1"
blueprint = connection.get_uobject(blueprint_path)
print("Blueprint: ", blueprint)
# >>> UObject: /Game/Maps/TestMap.TestMap:PersistentLevel.BUA_TestBlueprint_C_1, of Class /Game/Blueprints/BUA_TestBlueprint.BUA_TestBlueprint_C
```

You can get remote preset from a connection, by name:

```python
preset_name = "RCP_TestPreset"
preset = conn.get_preset(preset_name)
```

You can get assets from the database, according to various filter, using the query() method:
```python
def query(self, query: str="", package_names: List[str]=[], class_names: List[str]=[], package_paths: List[str]=[], recursive_classe_exlusion_set: List[str]=[], recursive_path: bool=False, recursive_classes: bool=False):
        ''' Query an Asset in the registry according to filters:

            query: The text you want to match in an asset's name. Leaving this field an empty string returns all results.
            package_names: Restricts the search to exact matches of the specified packages. The format of the value is an array of strings, such as ["/Game/MyFolder/MyAsset"].
            class_names: Restricts the search to exact matches of the specified class names. The format of the value is an array of strings.
            package_paths: Restricts the search to any packages that contain the specified paths. For example, ["/Game/MyFolder"] will only return assets with "/Game/MyFolder" in their asset path. The format of the value is an array of strings.
            recursive_classe_exlusion_set: When searching for matching classes recursively, you can specify any classes you want to exclude from the results. The format of the value is an array of strings.
            recursive_path: A boolean specifying whether to search subfolders of the paths specified in PackagePaths.
            recursive_classes: A boolean specifying whether to look at subclasses of classes specified in ClassNames. 
        '''
```
## URemoteObject

This is the object representing a link to the remote object in the Unreal session.

You can set / get property remotely as normal property:
```python
# Access property directly on URemoteObject object:
auto_lod_generation = remote_obj.bEnableAutoLODGeneration
# Set property the same way:
remote_obj.bEnableAutoLODGeneration = True
```
dir(remote_obj) will show the remote properties ( and functions ) available on that object.

Function can be run by name, with arguments as keyword argument ( if needed ), function exposed on a blueprint can be executed as well.

```python
# And a function with argument(s) too and a return value:
function_result = blueprint.run_function("SimpleTestFuncArgs", MyString="Hello from python !")
print("Function result: ", function_result)
# ---> In Unreal: LogBlueprintUserMessages: [BUA_TestBlueprint_C_UAID_D89EF37396CEAA5E01_2120751343] Hello from python !
# >>> Function result: {'OutputData': True, 'MessagePrinted': 'Hello from python !'}
```

## URemotePreset

This is the object representing a link to the remote preset in the Unreal session. More infos on presets [here](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/ScriptingAndAutomation/WebControl/RemoteControlPresetsAndWebApplication/GettingStartedWithRemoteControlPresets/).

You can get a preset form a valid connection, by name:

```python
# Get an preset object, by name.
preset_name = "RCP_TestPreset"
preset = conn.get_preset(preset_name)
print("Preset: ", preset)
# >>> Preset:  UObject: /Game/RCP_TestPreset.RCP_TestPreset, of Class RemotePreset
```

From that object, you can get the groups, properties, actor infos, or functions exposed. You can get / set properties, and run functions.

```python
# Get a preset exposed property:
preset_property = preset.get_property("Relative Location (SM_Lamp_Ceiling)")
print("Relative Location (SM_Lamp_Ceiling) value: ", preset_property.eval())
# >>> Relative Location (SM_Lamp_Ceiling) value: {'X': 330, 'Y': 10, 'Z': 0}

# Set a property value:
preset_property.set(Z=10.0)

# Get a function
preset_function = preset.get_function("My Lib Func (BPF_testFuncLib_C)")
print("Preset function: ", preset_function)
# >>> Preset function:  _URemotePresetFunction: My Lib Func (BPF_testFuncLib_C) (preset: RCP_TestPreset)
preset_function.run()
# ---> In unreal "Hello from lib !"
```

