XPS core framework has a preprocessor to facilitate some common OOP techniques that are typically carried out at 'compile time'.

# Symbols and Keywords

BIS reserves the "#" symbol in key strings for it's [createHashMapObject](https://community.bistudio.com/wiki/createHashMapObject) command.

Therefore, XPS introduces the following symbols and keywords for string keys:

## _  (underscore)

It should be known that if a variable is preceded with an underscore, it is reserved as private. Since HashmapObjects in Arma 3 do not support access modifiers on Properties or Methods, XPS has introduced an obfuscator to prevent unwanted or unintentional calls to a private property or method.

The preprocessor looks for any property or methods with an underscore as the first character and converts it to a Unique ID at 'compile time'. This means it could change every time it is preprocessed (e.g. preStart, preInit, etc..)

For example:
```
_typeA = [
	["#str",compileFinal {"TestObjectA"}],
	["#type","TestObjectA"],
	["_myVar",10],
        ["_method", { sqr(_self get "_myVar") }], 
        ["MainMethod", { _self call ["_method"] }]
]
```
After preprocessing, would look something like:
```
_typeA = [
	["#str",compileFinal {"TestObjectA"}],
	["#type","TestObjectA"],
	["7ef241bc",10],
        ["a5dd21c8", { sqr(_self get "7ef241bc") }], 
        ["MainMethod", { _self call ["a5dd21c8"] }]
]
```
And any attempt to call "_method" or access "_myVar" from an external function/method would not be possible.

## @  (at)

The "@" symbol is used in a variety of ways not just in programming languages but, also in written languages to denote *many* things.

Because of this vagueness, XPS has chosen to use this symbol to act as an '[append](https://community.bistudio.com/wiki/append)' symbol.

Any Type that inherits from a parent with a key starting with this symbol and a value of type Array, will have it's values appended to the parent values.

For example:
```
_typeA = [
	["#str",compileFinal {"TestObjectA"}],
	["#type","TestObjectA"],
	["@ArrayTest",[1,2,3]]
]

_typeB = [
	["#str",compileFinal {"TestObjectB"}],
	["#type","TestObjectB"],
	["#base",_typeA],
	["@ArrayTest",[4,5,1]]
]
```
After preprocessing, TypeB would look like:
```
_typeB = [
	["#str",compileFinal {"TestObjectB"}],
	["#type","TestObjectB"],
	["#base",_typeA],
	["@ArrayTest",[1,2,3,4,5,1]]
]
```

## @interfaces

Same as @ symbol with one caveat. To ensure multiple copies of the same interface are not processed into a single type definition, the keyword @interfaces does an insert with the "onlyUnique" parameter set as true. 

So:
```

_typeA = [
	["#str",compileFinal {"TestObjectA"}],
	["#type","TestObjectA"],
	["@interfaces",["IObject","IShape"]]
]

_typeB = [
	["#str",compileFinal {"TestObjectB"}],
	["#type","TestObjectB"],
	["#base",_typeA],
	["@interfaces",["IObject","IDummy"]
]
```
After preprocessing, TypeB would look like:
```
_typeB = [
	["#str",compileFinal {"TestObjectB"}],
	["#type","TestObjectB"],
	["#base",_typeA],
	["@interfaces",["IObject","IShape","IDummy"]
]
```

# Base Methods

When the createhashmapobject command is invoked, any keys that exist in the child object will 'override' or rewrite Properties and Methods of the parent object if they are the same. This is very handy feature in OOP but sometimes, it might be useful to be able to extend the base method rather than completely overwrite it. 

XPS introduces a dot-notation method key (and its code) for base classes directly into the child object for ease of access. It works by Prefixing the Method with the base type name.

For example:
```
_typeA = [
	["#str",compileFinal {"TestObjectA"}],
	["#type","TestObjectA"],
	["Method",{ "Hello"; }]
]

_typeB = [
	["#str",compileFinal {"TestObjectB"}],
	["#type","TestObjectB"],
	["#base",_typeA],
	["Method",{ "World!"}] // But I still want to access the base method!
]
```
After preprocessing, TypeB would look like:
```
_typeB = [
	["#str",compileFinal {"TestObjectB"}],
	["#type","TestObjectB"],
	["#base",_typeA],
	["TestObjectA.Method",{ "Hello"}],
	["Method",{ "World!"}]
]
```
With that in mind, now we can go back rewrite the base typeB to call the base method
```
_typeB = [
	["#str",compileFinal {"TestObjectB"}],
	["#type","TestObjectB"],
	["#base",_typeA],
	["Method",{ _self call ["TestObjectA.MethodA"] + "  World!"}]
]
```
After preprocessing, TypeB would look like:
```
_typeB = [
	["#str",compileFinal {"TestObjectB"}],
	["#type","TestObjectB"],
	["#base",_typeA],
	["TestObjectA.Method",{ "Hello"}],
	["Method",{ _self call ["TestObjectA.MethodA"] + "  World!"}]
]
```
and calling `call ["Method"]` on typeB would result in `"Hello World!'

Note: If a property or method is declared private with the underscore character, the obfuscation will pass through to the child object and is fully supported when accessing base methods that access a private property. However, you **CANNOT** access a private method or property from the base class in a child method because you will not know ahead of time what that obfuscation will be. So anyone inheriting from your type will never be able to access it directly. (That is a good thing)

Here is how it plays out:
```
_typeA = [
	["#str",compileFinal {"TestObjectA"}],
	["#type","TestObjectA"],
        ["_var", "Hello"],
	["Method",{ _self get "_var"; }]
]

_typeB = [
	["#str",compileFinal {"TestObjectB"}],
	["#type","TestObjectB"],
	["#base",_typeA],
	["Method",{ _self call ["TestObjectA.MethodA"] + "  World!"}] 
]
```
After preprocessing,
```
_typeA = [
	["#str",compileFinal {"TestObjectA"}],
	["#type","TestObjectA"],
        ["84ec214a", "Hello"],
	["Method",{ _self get "84ec214a"; }]
]

_typeB = [
	["#str",compileFinal {"TestObjectB"}],
	["#type","TestObjectB"],
	["#base",_typeA],
        ["84ec214a", "Hello"],
	["TestObjectA.Method",{ _self get "84ec214a"; }]
	["Method",{ _self call ["TestObjectA.MethodA"] + "  World!"}] 
]
```

# Attributes

XPS introduces a way to include attributes for preprocessing. 

Attributes are ways to tell the preprocessor additional directions about what to do with a specific property or method. For example, perhaps you only want to delcare a method if certain conditions are met. Or you want to mark a Method or Property obsolete. You can use attributes.

You can classify an Attribute by making it the third element of the Key/Value Pair. These Attributes do not exist once the definition has been converted to a <HashmapObject>. The createHashmapObject command only cares about the first two elements and attributes will be discarded when instantiation occurs.

	```code
	["Key", "Value", [<Array> of Attribute Arrays] ]
        ```
Supported Attributes in the preprocessor are:

- `["OBSOLETE"]`
- `["CONDITIONAL",{code}]` - must return a boolean
- `["VAILDATE_ALL", value]` - see BIS command isEqualTypeAll
- `["VAILDATE_ANY", value]` - see BIS command isEqualTypeAny
- `["VAILDATE_PARAMS", value]` - see BIS command isEqualTypeParams
- `["VAILDATE_TYPE", value]` - see BIS command isEqualTypeType

However, you can define any Attribute as long as it is in an array. The preprocessor will ignore custom attributes but, the first element MUST be a string. This is good if you want to run your own custom preprocesser (or extend this one).

Example of using a Conditional Attribute to only declare a Method if a required version of Arma is true:
```
[
	["#str",compileFinal {"TestObjectB"}],
	["#type","TestObjectB"],
	["#base",_typeA],
        ["Method", { hint "Hello" }],
	["TestMethod",{ "Test"},[ ["CONDITIONAL",{ reqversion }] ]]
]
```
After processing, the `TestMethod` would not be in the definition.