Classes are Great at Holding Information of a Product or Item 

since it can Easily Share it Between Scripts



>to Create a Class in Godot you Simply Use

```
class_name Assets
```

>if you want to "Expand" on the Code you simply use Extend

```
extend Assets
```

>if you want to Simply Share the Code Between Scripts

```
@export var NAME:Assets
```

this is how it looks as a Example

```
extends Resource
class_name Assets


@export var Product:PackedScene 
@export var Name: String = ""
`@export var Price: float = 0
```



this is how you Access the Code

```
extends Node2D

@export var Item:Assets
	
func _ready():
	#Simply Type the "Name" you want to Acess
```
