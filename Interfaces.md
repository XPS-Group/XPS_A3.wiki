# Introduction

Interfaces are a contract to ensure that a Type Definition meets a standard when it's properties and methods are called via code. 

For Example:
Lets say you have a Type Definition - *circle.sqf*
```
[
   ["#type", "Circle"],
   ["Color","ColorGreen"],
   ["Radius", 1],
   ["GetArea", { pi * sqr(_self get "Radius"); }]
]
```

and you have a line of code in a function:
```
_myCircle = createhashmapobject [TAG_typ_Circle]
_mycircle set ["Color","ColorRed"];
_mycircle set ["Radius",5];
_areaofcircle = _myCircle call ["GetArea"];
```
If the type definition ever had it's method changed from "GetArea" to "CalcArea" or let's say, someone set "Color" to an RGBA array for some reason, your function would be **broken** by those changes. To counteract that, you would have to both check Color exists and GetArea exists and fail softly in several conditions that you can't account for.

An alternative is to use an Interface. Let's say, we have an Interface *IShape.sqf* that is defined as `TAG_ifc_IShape`
```
[
   ["Color","STRING"],
   ["GetArea", "CODE"]
]
```
We can use the [XPS_fnc_checkInterface](https://xps-group.github.io/#SQFPackage:main.typeHandlers.XPS_fnc_checkInterface) function to check all those conditions at once:
```
_myCircle = createhashmapobject [TAG_typ_Circle]
_mycircle set ["Color",[1,1,1,1]];
_mycircle set ["Radius",5];
private _continue = [_myCircle, TAG_ifc_IShape, false] call XPS_fnc_checkInterface; // False param means do not allow them to have nil values
if (_continue) then {
   _areaofcircle = _myCircle call ["GetArea"];
} else { "ERROR!!!" };
```
The above would result in the Error condition. Because setting "Color" to an array is invalid.

As an added meaasure, when a type definition has a "@interfaces" property, it is checked after preprocessing to ensure it is valid and does not compile if it does not pass all Interface Checks. This is helpful during development of the types themselves.

So the following would fail to produce the type and also generate an error in the RPT file:
```
[
   ["#type", "Sphere"],
   ["@interfaces",["TAG_ifc_IShape"]],
   ["Radius", 1],
   ["GetArea", {4 * pi * sqr(_self get "Radius"); }]
]
```
Because the "Color" property *does not exist*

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