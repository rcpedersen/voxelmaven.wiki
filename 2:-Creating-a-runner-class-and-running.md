Now we're going to make a runner class. This will use the MyAwesomeShape class you wrote in the last step to actually create an object. 

Start by creating a class in src/main/java/runner called MyAwesomeShapeRunner. Use this template to start. 
```
package runner;
import java.io.IOException;

public class MyAwesomeShapeRunner {
    public static void main(String[] args) throws IOException {
    }
}
```
##Filling out the main method
To your main method, add 
```
Shape sphere = new MyAwesomeShape(100);
MeshMaker.writeMesh(sphere, "src/main/resources/sphere.stl");
```
This creates an instance of your sphere with radius 100. Then it passes it into MeshMaker, which calls inShape on every relevant (x,y,z) coordinate, converts this into a mesh, and then writes it to a file. 
##Writing your shape to an STL file
Run MyAwesomeShapeRunner. It should produce a file in src/main/resources that looks like this: 
![](https://github.com/rcpedersen/voxelmaven/blob/master/img/sphere.png)
##Up next

[3: Adding and subtracting objects](https://github.com/rcpedersen/voxelmaven/wiki/3:-Adding-and-Subtracting-Objects)