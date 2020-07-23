With the User Functions, you can Define Custom search Targets and Custom3D Markers.

> Remark:
These functions need to be called from a CLib Context. The easiest way todo that from a mission creator perspective is to eather use [CLib_fnc_registerEntryPoint](https://takticool.github.io/CLib/#/core/misc?id=clib_fnc_registerentrypoint) or [MissionModules](https://takticool.github.io/CLib/#/core/missionModuleLoader)


### Streamator_fnc_addSearchTarget
Add a Target to Search for

Parameter(s):    
- Name of Target [`<String>`]
- Target [`<Object>`], [`<String>`], [`<Location>`], [`<Array>`]
- Distance Offset [`<Number>`] (Default: 5)
- Hight Offset [`<Number>`] (Default: 1)

```sqf
["Bob", bob, 3, 1.5] call Streamator_fnc_addSearchTarget;
["Kavala", nearestLocation [[3458.67,12966,0], ""], 300, 200] call Streamator_fnc_addSearchTarget;
["My Hideout", [14471.3,6184.96,0], 50, 25] call Streamator_fnc_addSearchTarget;
["My Marked Place", "MyMarker", 50, 25] call Streamator_fnc_addSearchTarget;
```

### Streamator_fnc_addCustom3dIcon
Streamator_fnc_addCustom3dIcon is a Wrapper for [CLib_fnc_add3dGraphics](https://takticool.github.io/CLib/#/3dGraphics?id=clib_fnc_add3dgraphics) that adds the ability to hide the icons via F3

Remark(s):  
For removing Custom Icons use [CLib_fnc_remove3dGraphics](https://takticool.github.io/CLib/#/3dGraphics?id=clib_fnc_remove3dgraphics)

Parameter(s):  
- Icon ID [`<String>`]
- CLib GraphicsData [`<3dGraphicsData>`]

[Reference/Example Code](https://takticool.github.io/CLib/#/3dGraphics?id=clib_fnc_add3dgraphics)

[`<Control>`]: https://community.bistudio.com/wiki/Control
[`<Anything>`]: https://community.bistudio.com/wiki/Anything
[`<Config>`]: https://community.bistudio.com/wiki/Config
[`<Object>`]: https://community.bistudio.com/wiki/Object
[`<String>`]: https://community.bistudio.com/wiki/String
[`<Number>`]: https://community.bistudio.com/wiki/Number
[`<Array>`]: https://community.bistudio.com/wiki/Array
[`<Position>`]: https://community.bistudio.com/wiki/Position
[`<Color>`]: https://community.bistudio.com/wiki/Color
[`<Boolean>`]: https://community.bistudio.com/wiki/Boolean
[`<Code>`]: https://community.bistudio.com/wiki/Code
[`<Group>`]: https://community.bistudio.com/wiki/Group
[`<Location>`]: https://community.bistudio.com/wiki/Location
[`<Structured Text>`]: https://community.bistudio.com/wiki/Structured_Text
[`<Waypoint>`]: https://community.bistudio.com/wiki/Waypoint
[`<Task>`]: https://community.bistudio.com/wiki/Task
[`<3dGraphicsData>`]: https://takticool.github.io/CLib/#/3dGraphics?id=graphics-data