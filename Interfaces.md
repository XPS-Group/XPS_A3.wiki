# Introduction

Interfaces are a contract to ensure that a Type Definition meets a standard when it's properties and methods are called via code. 

For Example:
Lets say you have a Type Definition - *circle.sqf*
'''
[
   ["#type", "Circle"],
   ["Color","ColorGreen"],
   ["Radius", 1],
   ["GetArea", { pi * sqr(_self get "Radius"); }]
]
'''
and a Type Definition - *sphere.sqf*
'''
[
   ["#type", "Sphere"],
   ["Color","ColorBlue"],
   ["Radius", 1],
   ["GetArea", {4 * pi * sqr(_self get "Radius"); }]
]
'''
and you have a line of code in a function:
```
_myCircle = createhashmapobject [TAG_typ_Circle]
_mycircle set ["Color","ColorRed"];
_mycircle set ["Radius",5];
_areaofcircle = _myCircle call ["GetArea"];
```
If the type definition ever had it's method changed from "GetArea" to "CalcArea" or let's say, removed "Color" to an RGBA array for some reason, your function would be **broken** by that change. To counteract that, you would have to both check Color exists and GetArea exists and fail softly in several conditions.

An alternative is to use an Interface. Let's say, we have an Interface *IShape.sqf*
```
[
   ["Color","STRING"],
   ["GetArea", "CODE"]
]
```
We can use the [XPS_fnc_checkInterface](https://xps-group.github.io/#SQFPackage:main.typeHandlers.XPS_fnc_checkInterface) function to check all those conditions at once:
```
private _continue = [TAG_typ_Circle, TAG_ifc_IShape, false] call XPS_fnc_checkInterface;
if (_continue) then {
   _myCircle = createhashmapobject [TAG_typ_Circle]
   _mycircle set ["Color","ColorRed"];
   _mycircle set ["Radius",5];
   _areaofcircle = _myCircle call ["GetArea"];
} else { "ERROR!!!" };
```
As an added meaasure, when a type definition has a "@interfaces" property, it is checked after preprocessing to ensure it is valid and does not compile if it does not pass all Interface Checks.

# Structure

An Interface is defined as an Array of Key/Value pairs where the Key is the HashmapObject Key to check and the value is the standard BIS 'TYPES' (e.g. "STRING", "CODE", "NUMBER", "ARRAY", etc..)

Interfaces are usually identified by a capitalized letter I in front of the name. For example, IShape instead of just Shape.

example.sqf
```
[
   ["PropertyA","NUMBER"],
   ["MethodA", "CODE"]
]
```
Note: The SQF *must* return an array. 

# CfgTypeDefinitions.hpp

XPS uses a base class called **Enhanced_XPS_Type_Definitions** to preprocess and build the final interface array.

To declare your Interface in the mission, you must create an hpp file and declare it like so:

CfgTypeDefinitions.hpp
```
class Enhanced_XPS_Type_Definitions {
   class MyAddon {
      class IName {
         file = "x\...filepath....\fileNamesqf";
         type = "ifc";
      }
   };
};
```
This entry would be stored in a global variable `MyAddon_ifc_IName`

No preprocessing occurs on an Interface. They are just simple, structured Arrays at the end of the day