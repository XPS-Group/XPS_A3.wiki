XPS core framework has a preprocessor to facilitate some common OOP techniques that are typically carried out at 'compile time'.

# Preprocessor Symbols and Keywords

BIS reserves the "#" symbol in key strings for it's [createHashMapObject](https://community.bistudio.com/wiki/createHashMapObject) command.

Therefore, XPS introduces the following symbols and keywords for string keys:

## @

The "@" symbol is used in a variety of ways not just in programming languages but, also in written languages to denote *many* things.

Because of this vagueness, XPS has chosen to use this symbol to act as an '[append](https://community.bistudio.com/wiki/append)' symbol.

Any Type that inherits from a parent with a key starting with this symbol, will have it's values appended to the parent values.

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