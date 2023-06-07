In XPS, a Type Definition is the term applied to the array used when creating a HashmapObject with the createhashmapobject command.

Type Definitions in XPS are:
* created in an SQF file (like a function)
* preproccessed and initialized in a CfgTypeDefinition.hpp file (like a function)
* stored in a global variable (like a function)

# Structure

The structure of a Type Definition is an Array consisting of (at minimum) a list of Key/Value pairs.

example.sqf
```
[
  ["PropertyA","value"],
  ["MethodA", { hint "Method"; }]
]
```
Note: The SQF *must* return an array. 

In XPS, there is a third element which can be used to provide attributes to the preprocessor See Advanced

# CfgTypeDefinitions.hpp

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
  * allowNils - 0 or 1 - when the array is being built, the last thing it does is an [Interface] Check. If a key/value pair matching the Interface has a nil value, the interface check cannot determine the value type. Therefore, it would fail. Use a 1 to bypass if you define nil values on any Properties.