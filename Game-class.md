#  <u>Game class</u>

### The game class is one of the controller classes the engine has. It is used to create the basic structure of your program.



## 1. <span style="color:lightGreen">display(String name)</span>

This is the method used to create a new [Display](https://github.com/Pegacraft/Age-engine/wiki/Display-class)(Window). 

### Parameters:

`String name:` The name you want to register the [display](https://github.com/Pegacraft/Age-engine/wiki/Display-class) with.

### Examples:

```java
Display display = Game.display("Main");
```

## 2. <span style="color:lightGreen">addScene(Scene scene, String alias)</span>

This method is used to register a new [scene](https://github.com/Pegacraft/Age-engine/wiki/Scene-class) to your program. 

### Parameters:

`Scene scene:` The [scene](https://github.com/Pegacraft/Age-engine/wiki/Scene-class) you want to register. 

`String alias:` The name you want to register the [scene](https://github.com/Pegacraft/Age-engine/wiki/Scene-class) with.

### Examples:

```java
Game.addScene(new GameScene(), "Game");
```

 ```java
Scene MenuScene = new MenuScene();
Game.addScene(MenuScene, "Menu");
 ```

## 3. <span style="color:lightGreen">setFrameRate(int frameRate)</span>

This method is used to set a custom refresh rate to the logic and the render loop. If this method is not used, the frame rate will be set to 60.

### Parameters:

`int frameRate:` The refresh rate you want the program to be looped with.

### Examples:

```java
Game.setFrameRate(120);
```

## 4. <span style="color:lightGreen">start()</span> 

This method is used to start the render and the Logic loop. It basically brings the program to life.

### Examples:

```java
Game.start();
```

 

## Getters and Setters:

### <span style="color:green">getScene(String alias)</span> 

returns the [scene](https://github.com/Pegacraft/Age-engine/wiki/Scene-class) with the given alias.

### <span style="color:green">getScenes()</span> 

returns an map object `Map<String, Scene>` with all registered [scenes](https://github.com/Pegacraft/Age-engine/wiki/Scene-class).

### <span style="color:green">getDisplays()</span> 

returns an map object `Map<String, Display>` with all registered [displays](https://github.com/Pegacraft/Age-engine/wiki/Display-class).