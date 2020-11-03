# <u>Graphics class</u>

### This class is another controller class of the engine. It shouldn't be initialised. It handles stuff like rendering and the graphics loop.

## 1. <span style="color:lightgreen">moveCam(int x, int y)</span>

This method is used to move the camera to a different location on screen. `x` and `y` are the top left corner of the cam.

### Parameters:

`int x:` The x position the camera should be set to.

`int y:` The y position the camera should be set to.

### Examples:

```java
//Moves the cam to x: 100, y: 100
Graphics.moveCam(100, 100);
```

## Getter and Setter:

## <span style="color:green">getCamPos()</span>

Returns the camera position as a `Point`.

## <span style="color:green">screenCenter()</span>

Returns the exact center of the screen as a `Point`.

## Public variables:



## <span style="color:pink">g</span>

This variable is the normal `Graphics2D` object. It is used to render and draw graphics.

### Examples:

```java
//Draws a rectangle from x: 0, y: 0 to x: 100, y: 100
Graphics.g.fillRect(0, 0, 100, 100);
```

## <span style="color:pink">stdWidth</span>

This variable sets the standard width, the [displays](https://github.com/Pegacraft/Age-engine/wiki/Display-class) will have.

### Example:

```java
//Sets the standard width to 800px
Graphics.g.stdWidth = 800d;
```



## <span style="color:pink">stdHeight</span>

This variable sets the standard height, the [displays](https://github.com/Pegacraft/Age-engine/wiki/Display-class) will have.

### Example:

```java
//Sets the standard height to 800px
Graphics.g.stdHeight = 800d;
```



