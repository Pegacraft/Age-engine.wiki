# <u>Mouse listener</u>

### The mouse listener is used to interact with your [scene](https://github.com/Pegacraft/Age-engine/wiki/Scene-class) via the mouse. This class doesn't need to be initialized. You can access it via the `mouseListener` variable in the [scene ](https://github.com/Pegacraft/Age-engine/wiki/Scene-class).

## 1. <span style="color:lightgreen">addEvent(MouseButtons button, Predicate<MouseEvent> function)</span>

### <span style="color:lightgreen">addEvent(MouseButtons button, Consumer<MouseEvent> function, boolean blocking)</span>

This method is used to add an event to the [scene](https://github.com/Pegacraft/Age-engine/wiki/Scene-class). It executes a set of commands if a certain mouse button is pressed.

`MouseButtons button:` This is the mouse button you want to be pressed. It uses an `enum` named `MouseButtons` to simplify the process of adding an mouse button to the event. (e. g. `MouseButtons.LEFT_CLICK`)

`Predicate<MouseEvent> function:` The set of commands you want to execute (e. g. `e -> {System.out.println("Hello")}`).

`boolean blocking:` If true: disables all processing of the mouse button. If false: enables all processing of the mouse button.

### Examples:

```java
mouseListener.addEvent(MouseButtons.LEFT_KLICK, e -> {
    System.out.println("Left mouse button pressed!");
});
```

```java
mouseListener.addEvent(MouseButtons.LEFT_KLICK, e -> {
    System.out.println("Left mouse button pressed!");
}, true);
```



## 2. <span style="color:lightgreen">deleteEvent(MouseButtons button, Predicate<MouseEvent> function)</span>

This method is used to remove an event in the [scene](https://github.com/Pegacraft/Age-engine/wiki/Scene-class).

### Parameters:

`MouseButtons button:` This is the mouse button of the event you want to be deleted. It uses an `enum` named `MouseButtons` to simplify the process of removing an mouse button from the program. (e. g. `MouseButtons.LEFT_CLICK`)

### Examples:

```java
//Add an mouse event.
mouseListener.addEvent(MouseButtons.LEFT_KLICK, LClick());

//Remove the mouse event.
mouseListener.deleteEvent(MouseButtons.LEFT_KLICK, LClick());

//The method that gets executed by the mouse event
private void LClick(){
    System.out.println("Left mouse button pressed!");
}
```



## 3. <span style="color:lightgreen">isMouseInside()</span>

This method returns `true` if the mouse is inside the [window](https://github.com/Pegacraft/Age-engine/wiki/Display-class) and `false` if not.

### Examples:

```java
if(mouseListener.isMouseInside()){
    System.out.println("Mouse is inside!");
}
```



## 4. <span style="color:lightgreen">isHeld(int mouseButton)</span>

This method returns `true` if the specified mouse button is held down and `false` if not.

### Parameters:

`int mouseButton:` The mouse button you want to be held. (e. g. `1` for the left mouse button)

### Examples:

```java
if(mouseListener.isHeld(1)){
    System.out.println("Left mouse button is held!");
}
```

## Getter and setter:

### <span style="color:green">getMousePos()</span>

Returns the position of the mouse as a `Point`.

