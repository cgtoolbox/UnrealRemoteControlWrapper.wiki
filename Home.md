This module is a wrapper around the two ways of executing commands remotely in Unreal, using python.

The first one [upyrc](https://github.com/cgtoolbox/UnrealRemoteControlWrapper/wiki/UPYRC) (Unreal PYthon Remote Control) is a wrapper around the [Remote Control API HTTP](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/ScriptingAndAutomation/WebControl/) plugin.

![remplug](https://github.com/cgtoolbox/UnrealRemoteControlWrapper/assets/6709327/9d7d1c68-5061-4dad-a724-f3689700b5fa)

The second one, [upyre](https://github.com/cgtoolbox/UnrealRemoteControlWrapper/wiki/UPYRE) (Unreal PYthon Remote Execution) is a wrapper / helper around the python "remote execution" feature, which allows you to execute python code in Unreal, from another python process, using network sockets. For instance, from another DCC which supports python ( Houdini, Maya, ... )

![pyrem](https://github.com/cgtoolbox/UnrealRemoteControlWrapper/assets/6709327/f70d29fe-2904-49b8-a57d-1a532ec9bf72)

Both modules are gathered under "upyrc".

## Install

It's available on pip:

`pip install upyrc`


## Requirements

Python 3.9+, with requests and Jinja2, Unreal 5+.


## Test data

A Unreal project containing test data is available here: :link:[UnrealRemoteControlTestData](https://github.com/cgtoolbox/UnrealRemoteControlTestData)
You can use the test script files in here: :link:[UnrealRemoteControlWrapper/tests](https://github.com/cgtoolbox/UnrealRemoteControlWrapper/tree/main/tests) with that project loaded.
The project is saved with Unreal 5.3.