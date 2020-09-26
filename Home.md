# SVGPathAndroid
Simple library for generating [Path](https://developer.android.com/reference/android/graphics/Path) from svg path data written in Kotlin

![cookie monster](https://github.com/slaviboy/SVGPathKotlin/blob/master/screens/croped.gif)

## About
The library is converting a svg path data passed as string, to a Commands that are used for generating [**Path**](https://developer.android.com/reference/android/graphics/Path), that way a svg path can be draw on any View, just by its raw string data. There are two classes that can be used for generating path from svg path data:
* **SvgPath** - for generating single path
* **SvgPathGroup** - for generating multiples paths, combined in a group

## Command
Command is a class that holds all the commands generated from the raw path data string. The class has a **type** property which specify the type of the command. To learn more about the paths types and how they work you can read the official documentation [here](https://www.w3.org/TR/SVG/paths.html)

Supported types are:
* **TYPE_a** - elliptical arc
* **TYPE_A** - elliptical arc
* **TYPE_c** - curve to
* **TYPE_C** - curve to
* **TYPE_h** - horizontal line to
* **TYPE_H** - horizontal line to
* **TYPE_v** - vertical line to
* **TYPE_V** - vertical line to
* **TYPE_l** - line to
* **TYPE_L** - line to
* **TYPE_m** - move to
* **TYPE_M** - move to 
* **TYPE_q** - quadratic Bézier curve to
* **TYPE_Q** - quadratic Bézier curve to 
* **TYPE_s** - shorthand/smooth curve to
* **TYPE_S** - shorthand/smooth curve to 
* **TYPE_t** - shorthand/smooth quadratic Bézier curve to
* **TYPE_T** - shorthand/smooth quadratic Bézier curve to
* **TYPE_z** - close path
* **TYPE_Z** - close path 

#### Initial commands
The class has property **coordinates** which has the coordinates for that particular command that and are stored as DoubleArray. First when new SvgPath is created and raw path data is passed as string, the string value is used to generate the **initial commands**. Those commands are direct copy of the path data string, but the extracted type is converted into integer representation and the coordinates are extracted into a DoubleArray. For example if the string is "C100,100 250,100 250,200", the type is TYPE_C and the coordinates are doubleArrayOf(100.0, 100.0 250.0, 100.0, 250.0, 200.0).

#### Absolutized commands
After the initial commands are retrieved, they are converted into absolutized commands. That means if the type is lower cased 'v', 't', 's',.., then it is converted into its corresponding upper case command 'V', 'T', 'S'... You can read more about relative and absolute commands [here](https://www.w3.org/TR/SVG/paths.html): 

#### Normalized commands
After the absolutized commands are retrieved, they are converted into normalized commands. That means all type except the 'M' and 'C' types are converted into type 'C' commands (curve to commands). That way it can be set on graphics Path using the cubicTo() method that is available. For example if we have the raw path string "A 5 25 0 0 1 8 8", that meand the type is TYPE_A with absolutized coordinates doubleArrayOf(5.0, 25.0, 0.0, 0.0, 1.0, 8.0, 8.0). From there the commands is converted from type **TYPE_A** to **TYPE_C** command. This will set the coordinates for the new command to DoubleArray with values doubleArrayOf(3.909158882315682,-0.820818000692281,6.359173689638779,0.4041894029692692,8.0,8.0).

Those conversions are done using the object CommandOperations which is singleton class, with all the static methods necessary for the conversion. The class is used not only for the conversion, but also for parsing the raw svg path data as string and generating the initial commands.

## RenderProperties
RenderProperties is class that stores values used by the Paint object, when the path is being drawn.

Here is a list with all supported render properties
* **[strokeCap](https://developer.android.com/reference/android/graphics/Paint.Cap)** - The Cap specifies the treatment for the beginning and ending of stroked lines and paths
* **[strokeJoin](https://developer.android.com/reference/android/graphics/Paint.Join)** - 
The Join specifies the treatment where lines and curve segments join on a stroked path. 
* **[strokeWidth](https://developer.android.com/reference/android/graphics/Paint#setStrokeWidth(float))** - Set the width for stroking.
* **strokeColor** - The stroke solid color for the path
* **fillColor** - The fill solid color for the path
* **[opacity](https://developer.android.com/reference/android/graphics/Paint#setAlpha(int))** - Assigns the color's alpha value, leaving its r,g,b values unchanged.

Here is a example of creating and setting values for the RenderPorperties class

```kotlin
// create properties that will be used when drawing the path
val renderProperties = RenderProperties(
    strokeColor = Color.RED,
    strokeWidth = 5.0,
    opacity = 0.2
)
```

## MatrixD
MatrixD is class through which transformations to the paths are applied, it contains transformation matrix. The class is wrapped around the official [Matrix](https://developer.android.com/reference/kotlin/android/graphics/Matrix) class but it uses Double values instead of Float.

Here is a list with all supported transformations:
* **rotate** - rotate the path points to a given degree
* **translate** - translate the path points vertically and horizontally
* **scale** - scale the path points vertically and horizontally 
* **skew** - skew the path points vertically and horizontally 
* **flipHorizontal** - flip all path points horizontally 
* **flipVertical** - flip all path points vertically 
* **flipAll** - flip all path points horizontally and vertically

 There two ways to apply the transformations, first one is to apply it directly to the normalized commands

## SvgPath
SvgPath is a class that imports svg path data passed as string, and convert it to there corresponding commands, that can be used to draw graphic Path on a View using the canvas. The class has a MatrixD object which is transformation matrix, that is used to apply transformations to the path: rotate, scale, translate, skew. The class also have RenderProperties object, that is used to set properties used by the Paint object for the rendering of the path: strokeWidth, strokeColor, fillColor... The class uses the CommandOperations class to convert the path data string in to initial commands, and then convert them to absolutized commands and then finally to normalized commands.
 
The preferred string data formats are:
* **"M2,2 L8,-8"** - separated with semicolons
* **"M 2 2 L 8 -8"** - separated with empty spaces
 
Example of creating a SvgPath using Kotlin
``` Kotlin
// create SvgPath object using raw path data as string
val svgPath = SvgPath("M 10 80 Q 52.5 10, 95 80 T 180 80")

// apply transformation to the path using its matrix
svgPath.matrix.apply {
     postRotate(45.0)
     postSkew(0.5, 0.0)
}
```

After the initial creation of the path, it can be draw on your View using the onDraw() method using the canvas object.

```Kotlin
override fun onDraw(canvas: Canvas) {
    svgPath.draw(canvas, paint)
}
```

## Custom Drawing
![cookie monster](https://github.com/slaviboy/SVGPathKotlin/blob/master/screens/custom.png)

To access **paint**, **canvas** or **path** object, the onDraw function from the SvgPath can be used, with callback that will be called every time a redraw of the View is invoked. The function lets you access to the three parameter [Canvas](https://developer.android.com/reference/android/graphics/Canvas), [Paint](https://developer.android.com/reference/android/graphics/Paint) and [Path](https://developer.android.com/reference/android/graphics/Path), that way transformation can be done to the canvas, or change paint properties for example set gradient color using the [Shader](https://developer.android.com/reference/android/graphics/Shader) property. And also use the path object, to draw it on canvas or make some changes to it.  
 

Here is a example on how to use the onDraw method with callback
```Kotlin
svgPath.onDraw { canvas, paint, path ->
  // here you can draw your path with custom properties
}
```
_**You can check the full source code of drawing the Bulgaria map using linear gradient [here](https://github.com/slaviboy/SVGPathKotlin/blob/master/app/src/main/java/com/slaviboy/svgpathexample/views/SvgPathView.kt)**_

## SvgPathGroup
Class that can import multiple svg path data strings, and convert them to a SvgPath objects, that can be drawn on a View using the canvas. The constructor also support SvgPath object that are stored in array list. Just as the SvgPath class, here you can specify the transformation matrix using MatrixD object and the properties for the Paint when drawing the path using RenderProperties object. When you set RenderProperties for the those properties are set to all paths in the group, but if you set the RenderProperties for a path individually the properties from the group are ignored, exception is the opacity which is combined from both opacities.
 
![cookie monster](https://github.com/slaviboy/SVGPathKotlin/blob/master/screens/multi.png)
 
Example of creating a SvgPathGroup using Kotlin
``` Kotlin
// create SvgPathGroup using multiple path data strings
val svgPathGroup = SvgPathGroup(
    "M2,2 L8,8",
    "M2,8 L5,2 L8,8",
    "M2,2 Q8,2 8,8",
    "M2,5 C2,8 8,8 8,5",
    "M2,2 L8,2 L2,5 L8,5 L2,8 L8,8",
    "M2,5 A 5 25 0 0 1 8 8",
    "M2,5 S2,-2 4,5 S7,8 8,4",
    "M5,2 Q 2,5 5,8",
    "M2,2 Q5,2 5,5 T8,8"
) 
 
// apply transformation to all paths using its matrix
svgPathGroup.matrix.apply {
     postRotate(45.0)
     postSkew(0.5, 0.0)
}

// set stroke color to BLUE for each path
svgPathGroup.renderProperties.strokeColor = Color.BLUE

// get the first path and change stroke color to RED
val svgPath = svgPathGroup.svgPaths[0]
svgPath.renderProperties.strokeColor = Color.RED // now only the first path will be RED, all other paths will be BLUE
```
 
Just as the SvgPath, after the initial creation of the group, all paths from the group can be draw using the onDraw method from the View.

```Kotlin
override fun onDraw(canvas: Canvas) {
    svgPathGroup.draw(canvas, paint)
}
```
_**You can check the full source code of drawing multiple paths in a group [here](https://github.com/slaviboy/SVGPathKotlin/blob/master/app/src/main/java/com/slaviboy/svgpathexample/views/SvgPathGroupView.kt).**_

## Transformations
The transformations applied to the matrix of the group are applied to all members of the group, but the transformations set to individual paths using there matrix is also taken into account. The transformation from both matrices the one for the group and the matrix available to each path individually are concatenated. That means, if first path is rotated to 45 degrees, and then the whole group is rotated to 90 degrees the first path will be rotated to 45+90 = 135 degrees in total. That allows to applying transformation to each path individually, but also leaves option to set transformations to the whole group without cancelling the individual transformation. 

``` Kotlin
// create SvgPathGroup using multiple path data strings
val svgPathGroup = SvgPathGroup(
    "M2,2 L8,8",
    "M2,8 L5,2 L8,8",
    "M2,2 Q8,2 8,8",
    "M2,5 C2,8 8,8 8,5",
    "M2,2 L8,2 L2,5 L8,5 L2,8 L8,8",
    "M2,5 A 5 25 0 0 1 8 8",
    "M2,5 S2,-2 4,5 S7,8 8,4",
    "M5,2 Q 2,5 5,8",
    "M2,2 Q5,2 5,5 T8,8"
) 

// apply transformation to all paths using the group matrix
svgPathGroup.matrix.apply {
     postRotate(90.0) 
}

// get the first path and apply transformation to it only
val svgPath = svgPathGroup.svgPaths[0]
svgPath.matrix.apply { 
    postRotate(45.0)   // this will rotate the path to 45.0 + 90.0 = 135.0 degrees   
}
```

