# Type Definitions

In XPS, a Type Definition is the term applied to the array used when creating a HashmapObject with the createhashmapobject command.

Type Definitions in XPS are:
* created in an SQF file (like a function)
* preproccessed and initialized in a CfgTypeDefinition.hpp file (like a function)
* stored in a global variable (like a function)

## Structure

The structure of a Type Definition is an Array consisting of (at minimum) a list of Key/Value pairs.

exmaple.sqf
```
[
  ["PropertyA","value"],
  ["MethodA", { hint "Method"; }]
]
```
Note: The SQF *must* return an array. 

In XPS, there is a third element which can be used to provide attributes to the preprocessor See Advanced

## CfgTypeDefinitions.hpp

XPS uses a base class called **Enhanced_XPS_Type_Definitions** to preprocess and build the final type array.

To declare your Type Definition in the mission, you must create an hpp file and delcare it like so:

CfgTypeDefinitions.hpp
```
class Enhanced_XPS_Type_Definitions {
   class MyAddon {
      class typeName {
         file = "x\...filepath....\fileNamesqf";
         type = "typ";
         preprocess = 1;
         allowNils = 1;
      }
   };
};
```
This entry would be preprocessed, built, and stored in a global variable `MyAddon_typ_typeName`

Properties:
  * file - the filepath to the sqf file containing the Type Definition
  * type - either "typ" or "ifc" for Type Defintion or Interface.
  * preprocess - 0 or 1 - A 0 skips any preprocessing where as 1 enables it
  * allowNils - 0 or 1 - when the array is being built, the last thing it does is an Interface Check. If a key/value pair has a nil value, the interface check cannot determine if the value type. Therefore, it would fail. Use a 1 to bypass nil values.

# Interfaces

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
As an added meaasure, when a type definition has a "@interfaces" property, 
[append](https://community.bistudio.com/wiki/append)