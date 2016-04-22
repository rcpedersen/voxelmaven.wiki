First download and install voxelmaven if you haven't already using the instructions here: [https://github.com/rcpedersen/voxelmaven](https://github.com/rcpedersen/voxelmaven)
##Creating your own shape 
Make a new class file named MyAwesomeShape.java in the folder src/main/java/shape. 
Start with this template
```
package shape;

import javax.vecmath.Point3d;

public class MyAwesomeShape extends Shape {

	public MyAwesomeShape() {
	}

	@Override
	public boolean inShape(Point3d point) {
	}

	@Override
	public double[] getBounds() {
	}

}
```

In this example we'll be making a sphere. 
Let's add a constructor argument so the user can provide a radius for our sphere. 
```
int radius;
public MyAwesomeShape(int radius) {
	this.radius = radius;
}
```

Next we'll fill out the inShape method. This method will be called many times with a bunch of different points. It will need to return true if the point provided is inside the shape, and false if it is outside of the shape. 
For a sphere, if a point's distance to the center is less than the radius of the sphere, it's inside. Otherwise it's outside. Our sphere is centered at (0,0,0). With that in mind, our inShape method will look like this
```
@Override
public boolean inShape(Point3d point) {
	return point.distance(new Point3d(0, 0, 0)) <= radius;
}
```

Finally, we'll fill in the getBounds method. This method returns the bounds of our shape. The getBounds method should always return a double array with 6 elements. In order, these represent {xmin, xmax, ymin, ymax, zmin, zmax} of your shape. For our sphere centered at (0,0,0) the getBounds method will look like this: 
```
@Override
public double[] getBounds() {
	return new double[] { -radius, radius, -radius, radius, -radius, radius };
}
```

Next: Please see the [2: Creating a runner class](https://github.com/rcpedersen/voxelmaven/wiki/2:-Creating-a-runner-class-and-running)