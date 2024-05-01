**U**nreal **PY**thon **R**emote **C**ontrol

This module is a wrapper around the [Remote Control API HTTP](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/ScriptingAndAutomation/WebControl/) plugin, with support of actor access, as well as remote presets.

## Config

The script needs to have the remote API plugin installed on your Unreal project, as well as the server started, you can do that on the cmd:

```
WebControl.StartServer
WebControl.EnableServerOnStartup
```
More infos: [here](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/ScriptingAndAutomation/WebControl/QuickStart/).

By default, the script uses this port or hostname, it can be changed if needed to match the setting in Unreal.
```python
from upyrc import upyrc
upyrc.DEFAULT_HOST = "127.0.0.1"
upyrc.DEFAULT_PORT = 30010
```

## URConnection

Base URConnection object, to prepare an object to send requests to Unreal from.
```python
from upyrc.upyrc import URConnection
connection = URConnection()
```
You can check if the connection is valid using ping():
```python
print("Ping: ", connection.ping())
# >>> Ping: 0:00:00.015211
```

This is also the class needed to instanciate _URemoteObject. For instance, for that blue cube in the test data.

![BlueCube](https://github.com/cgtoolbox/UnrealRemoteControlWrapper/assets/6709327/aa256e31-3e03-4328-b864-ecb3ada67275)

To get the remote control path, just right click on the object in the outliner:
![remcontrol_path](https://github.com/cgtoolbox/UnrealRemoteControlWrapper/assets/6709327/5ce8c5cc-a457-4dac-a49b-f97bc52b3f98)

```python
connection = URConnection()
blue_cube_path= "/Game/Levels/L_upyrc.L_upyrc:PersistentLevel.StaticMeshActor_2"
blue_cube= connection.get_uobject(blue_cube_path)
```
Utility actor blueprint can be loaded as well:

```markdown
warning: Only actor utility blueprints are supported, editor utility blueprints are not, for editor utility blueprints, check [upyre](https://github.com/cgtoolbox/UnrealRemoteControlWrapper/wiki/UPYRE).
```

![utility_act](https://github.com/cgtoolbox/UnrealRemoteControlWrapper/assets/6709327/f2acb9bd-7240-45aa-bb51-e894df29e855)

```python
utility_actor_bp_path= "/Game/Levels/L_upyrc.L_upyrc:PersistentLevel.BPU_TestActorUtility_C_1"
utility_actor_bp= connection.get_uobject(utility_actor_bp_path)
print("Blueprint actor: ", utility_actor_bp)
# >>> UObject: /Game/Levels/L_upyrc.L_upyrc:PersistentLevel.BPU_TestActorUtility_C_1, of Class /Game/Blueprints/BPU_TestActorUtility.BPU_TestActorUtility_C
```

## Query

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

![preset](https://github.com/cgtoolbox/UnrealRemoteControlWrapper/assets/6709327/60fc1b87-43ee-46be-aa1f-e75ada1f631f)

You can get a preset form a valid connection, by name:

```python
# Get an preset object, by name.
preset_name = "RCP_PresetA"
preset = conn.get_preset(preset_name)
print("Preset: ", preset)
# >>> Preset:  UObject: /Game/RCP_PresetA.RCP_PresetA, of Class RemotePreset
```

![presetprops](https://github.com/cgtoolbox/UnrealRemoteControlWrapper/assets/6709327/cc046a4a-c13f-42eb-840f-68d5fbdb46e2)

From that object, you can get the groups, properties, actor infos, or functions exposed. You can get / set properties, and run functions.

```python
# Get a preset exposed property:
preset_property = preset.get_property("Relative Location")
print("Relative Location value: ", preset_property.eval())
# >>> Relative Location value: (X=-790.000000,Y=140.000000,Z=110.000000)

# Set a property value:
preset_property.set(Z=10.0)

# Get a function
preset_function = preset.get_function("Function from Preset")
print("Preset function: ", preset_function)
# >>> Preset function:  _URemotePresetFunction: Function from Preset (BPL_TestFuncLibrary_C) (preset: RCP_PresetA)
preset_function.run()
# ---> In unreal "Hello from preset !"
```