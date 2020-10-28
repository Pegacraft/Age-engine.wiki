# <u>Entity interface</u>

### This interface is the ground structure for creating an entity/object for a [scene](https://github.com/Pegacraft/Age-engine/wiki/Scene-class). It has to be implemented in another class.

### Examples:

```java
//implementation of the entity interface.
pulbic class Player implements Entity {
    @Override
    public void init() {
    }

    @Override
    public void logicLoop() {
    }

    @Override
    public void renderLoop() {
    }
}
```

Every class that inherits this interface will be called `entity` in this documentation.

## Use cases:

One of the most important use cases is creating an entity, that can be added to a [scene](https://github.com/Pegacraft/Age-engine/wiki/Scene-class).

The `Player` class from above could be added to a [scene](https://github.com/Pegacraft/Age-engine/wiki/Scene-class) like in the following example:

## Example:

```java
//The scene class
public class GameScene extends Scene {
    
    @Override
    public void init() {
        //initialisation of the player class.
        Player player = new Player();
        //assignment of the player entity to the scene.
        addObject(player);
    }

    @Override
    public void logicLoop() {
    }

    @Override
    public void renderLoop() {
    }
}
```

## 1. <span style="color:lightgreen">init()</span>

This method is executed once, when the entity is initialized.

## 2. <span style="color:lightgreen">logicLoop()</span>

This method gets executed 60 times per second (if you didn't change it with `Game.setFrameRate()`). It is most commonly used for the logic of the entity.

## 3. <span style="color:lightgreen">renderLoop()</span>

This method gets executed 60 times per second (if you didn't change it with `Game.setFrameRate()`). It is most commonly used for the graphics and design of the entity.

