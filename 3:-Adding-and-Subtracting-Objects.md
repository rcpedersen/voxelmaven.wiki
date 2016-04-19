One of the key features of VoxelMaven are binary operations to objects like adding, subtracting, and intersecting two shapes. 
Start with a blank main method in MyAwesomeShapeRunner
```
package runner;

import java.io.IOException;

public class MyAwesomeShapeRunner {
    public static void main(String[] args) throws IOException {

    }
}
```
##Union (adding)
To find the union of two shapes, first we'll create a sphere...

```
Shape sphere = new MyAwesomeShape(120).translate(0, 0, 100);
```

and a slightly smaller cube.

```
Shape cube = new Cube(200).translate(-100, -100, -100);
```

Then we'll call cube.union(sphere) (which returns a new object)

```Shape shape = cube.union(sphere);```

And then we'll write it to a file:

```MeshMaker.writeMesh(shape, "src/main/resources/shape.stl");```

After running your shape should look like this:

![](https://github.com/rcpedersen/voxelmaven/blob/master/img/union.png)

##Difference (subtracting)
Now replace the line

```
Shape shape = cube.union(sphere);
```

with 

```
Shape shape = cube.difference(sphere);
```

and run it again. 

Your shape should look like this:

![](https://github.com/rcpedersen/voxelmaven/blob/master/img/difference.png)

##Intersection
Now replace the line you just changed with

```
Shape shape = cube.intersection(sphere);
```

and run it again. 

Your shape should look like this:

![](https://github.com/rcpedersen/voxelmaven/blob/master/img/intersection.png)