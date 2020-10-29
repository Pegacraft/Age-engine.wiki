# <u> Hitbox class</u>

### This class is used to create hitboxes. These can be used in many different ways. Like listed below. The hitbox is an [entity](https://github.com/Pegacraft/Age-engine/wiki/Entity-interface) and theirfor needs to be added to a [scene](https://github.com/Pegacraft/Age-engine/wiki/Scene-class).

## Usage and use cases:

To create a hitbox, you need to initialise it like shown in the following example.

The constructor takes the following parameters:

`Point... points:` A set of points, which represent an n-shape. If only two points are given, it'll create another two points to form a rectangle. If only one point or no point is given, it'll throw an error.

```java
//Creates a hitbox that looks like a rectangle
Hitbox hitbox = new Hitbox(new Point(100, 100), Point(200, 200));

//add the hitbox to the scene
addObject(hitbox);
```

 ```java
//Creates a hitbox that looks like an triangle
Hitbox hitbox = new Hitbox(new Point(100, 100), new Point(100, 200), Point(200, 200));

//add the hitbox to the scene
addObject(hitbox);
 ```

## Use cases:

The main use case of a hitbox is collision detection, or checking if a point is inside a given shape.

This can be achieved via the following method:

## <span style="color:lightgreen">isInside(Point test)</span> or <span style="color:lightgreen">isInside(Hitbox test)</span>

This method returns `true` if a hitbox or a point is inside the hitbox that executed the method. 

### Parameters:

`Point test:` The point you want to test. (e. g. `new Point(100, 100)`)

`Hitbox test:` The hitbox you want to test. 

### Examples:

```java
//Create a hitbox
Hitbox hitbox = new Hitbox(new Point(100, 100), Point(200, 200));

//add the hitbox to the scene
addObject(hitbox);

//Check if a point is inside the hitbox
if(hitbox.isInside(new Point(150, 150))){
    System.out.println("The point is inside!");
}
```

```java
//Create two hitboxes
Hitbox a = new Hitbox(new Point(100, 100), Point(200, 200));
Hitbox b = new Hitbox(new Point(50, 50), Point(150, 150));

//add the hitboxes to the scene
addObject(a);
addObject(b);

//Check if hitbox b is inside the hitbox a
if(hitbox.isInside(b)){
    System.out.println("The hitbox b is inside!");
}
```

## Rotation of a hitbox:

Because rotating hitboxes is not as easy, as rotating a picture, this class includes a `rotate` method.

## <span style="color:lightgreen">rotate(double angle, int centerX, int centerY)</span> or <span style="color:lightgreen">rotate(double angle)</span>

### Parameters:

`double angle:` The angle by which the Hitbox should be turned in radians.

`int centerX:` The x Point, you want the hitbox rotated around.

 `int centerY:` The y Point, you want the hitbox rotated around.

If x and y point are not given, the method will calculate the middle of the hitbox and use that as an rotation point.

### Examples:

```java
//Create an hitbox
Hitbox a = new Hitbox(new Point(100, 100), Point(200, 200));

//add the hitbox to the scene
addObject(a);

//Rotate the hitbox a by 0.1 Rad around its center
a.rotate(0.1);
    
//Rotatae the hitbox a by 30 Deg around its center
a.rotate(Math.toRadians(30));

//Rotate the hitbox a by 0.1 Rad around x: 50, y: 50
a.rotatae(0.1, 50, 50);
```

## Rendering a hitbox:

Sometimes you want a hitbox to be rendered in your program for debug purposes or just for design.

You can do that via the following way:

```java
//Create an hitbox
Hitbox a = new Hitbox(new Point(100, 100), Point(200, 200));

//add the hitbox to the scene
addObject(a);

//Show the hitbox in the render loop.
@Override
    public void renderLoop() {
        //note if you cant see the object try using a different color to render it.
        Graphics.g.draw(a.getShape());
    }
```

## Getter and setter:

## <span style="color:green">getShape()</span>

Returns the `shape` of an hitbox.