~~~
extends Label
class_name Dialogue

#Collect Text Information
@export var UserName:String
@export var sentence:Array[String] = []

#Push the Array to the Front.
func _input(event: InputEvent) -> void:
	if not Input.is_action_just_pressed("ui_right"):
		return  # Ignore irrelevant input
	elif sentence.is_empty():
		print("No More Dialogue")
		set_text("")
		return
	# Show next sentence
	var sentence_to_string = sentence.pop_front()
	set_text(sentence_to_string)
