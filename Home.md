# SVGPathAndroid
Simple library for generating [Path](https://developer.android.com/reference/android/graphics/Path) from svg path data written in Kotlin

![cookie monster](https://github.com/slaviboy/SVGPathKotlin/blob/master/screens/croped.gif)

## About
The library is converting a svg path data passed as string, to a [**Path**](https://developer.android.com/reference/android/graphics/Path), that way a path can be draw on any View, just by its string data.There are two classes that can be used for generating path from svg path data:
* **SvgPath** - for generating single path
* **SvgPathGroup** - for generating multiples paths, combined in a group

## SvgPath
Class that imports svg path data, and convert it to canvas commands,that can be used to draw path on a View with the canvas. The class wraps some of the most common properties used by the [Paint](https://developer.android.com/reference/android/graphics/Paint) class as render porperties. It also allows for applying transformations, to the path points using the corresponding methods.

### Set Render Properties
Method that store property values, that will be used for set the Paint properties when the path is being drawn.

Here is a list with all supported render properties
* **[Cap](https://developer.android.com/reference/android/graphics/Paint.Cap)** - The Cap specifies the treatment for the beginning and ending of stroked lines and paths
* **[Join](https://developer.android.com/reference/android/graphics/Paint.Join)** - 
The Join specifies the treatment where lines and curve segments join on a stroked path. 
* **[StrokeWidth](https://developer.android.com/reference/android/graphics/Paint#setStrokeWidth(float))** - Set the width for stroking.
* **StrokeStyle** - The stroke solid color for the path
* **FillStyle** - The fill solid color for the path
* **[Opacity](https://developer.android.com/reference/android/graphics/Paint#setAlpha(int))** - Assigns the color's alpha value, leaving its r,g,b values unchanged.

### Set Transformations
The class supports path transformations, using a transformation matrix, that way the points for path can be exported after the transformation. The transformation are represented with simple methods, that are well known for that type of transforamtion.

Here is a list with all supported transformations:
* **rotate** - rotate the path points to a given degree
* **translate** - translate the path points vertically and horizontally
* **scale** - scale the path points vertically and horizontally 
* **skew** - skew the path points vertically and horizontally 
* **flipHorizontal** - flip all path points horizontally 
* **flipVertical** - flip all path points vertically 
* **flipCentral** - flip all path points horizontally and vertically

A custom transformation matrix can be applyed using the transform() method.Although those transformation can be done with, the methods provided from the [Canvas](https://developer.android.com/reference/android/graphics/Canvas), or with the [Path](https://developer.android.com/reference/android/graphics/Path#transform(android.graphics.Matrix)) transformation method, the SvgPath class has its own implementation, that applies transformations directly to all path points, that allows for exporting the transformed points. 

The preferred string data formats are:
* **"M2,2 L8,8"** - separated with semicolons
* **"M 2 2 L 8 8"** - separated with empty spaces


Example of creating a SvgPath using Kotlin
``` Kotlin
val dataString = "M 10 80 Q 52.5 10, 95 80 T 180 80"
val svgPath = SvgPath(dataString)
val center = svgPath.center

svgPath.save()
   .translate(-center.x, -center.y)
   .scale(0.4)
   .rotate(180.0)
   .skew(0.0, 0.0)
   .flipHorizontal()
   .strokeStyle(Color.BLACK)
   .fillStyle(Color.RED)
   .strokeWidth(2.0)
   .opacity(1.0)
```

After the initial creation of the path, it can be draw on your view using the onDraw method, and the canvas that is presented from it.

```Kotlin
override fun onDraw(canvas: Canvas?) {
    if (canvas != null) {
        svgPath.draw(canvas, paint)
    }
}
```

### Complex Drawing
![cookie monster](https://github.com/slaviboy/SVGPathKotlin/blob/master/screens/custom.png)

To made complex changes to the paint, canvas or path object, the onDraw function from the SvgPath can be used, with callback that will be called every time a redraw is invoked. The function uses three parameter [Canvas](https://developer.android.com/reference/android/graphics/Canvas), [Paint](https://developer.android.com/reference/android/graphics/Paint) and [Path](https://developer.android.com/reference/android/graphics/Path), that way transformation can be done to the canvas, or change paint properties for example set gradient color using the [Shader](https://developer.android.com/reference/android/graphics/Shader) property. And also use the path object, to draw it on canvas or make some changes to it.

Here is a example on how to use the onDraw method with callback
```Kotlin
svgPath.onDraw { canvas, paint, path ->
  // here you can make changes
}
```

## SvgPathGroup
Class that imports multiple svg path data strings, and convert it to SvgPath object, that can be drawn on a View with the canvas. The constructor also support SvgPath object that are stored in array list. 

![cookie monster](https://github.com/slaviboy/SVGPathKotlin/blob/master/screens/multi.png)

The group helps, for fast and smart conversion of multiple string of svg path data, it also support group transformations that will be applied to all SvgPath object in the group. Using this with translation over the group center, will allow you to rotation all paths around the group center. The transformations applied equally for the whole group have the same method names, as those for the SvgPath, but there are also method that applies different transformation values, for each path from the group separately

Here is a list of methods with separate transformations for each path
* **translateEach** - translate each path separately with value pairs
* **rotateEach** - translate each path separately with value pairs
* **scaleEach** - translate each path separately with value pairs
* **skewEach** - translate each path separately with value pairs 

Example of creating a SvgPathGroup using Kotlin
``` Kotlin
var svgPathGroup = SvgPathGroup(
   "M2,2 L8,8",
   "M2,8 L5,2 L8,8",
   "M2,2 Q8,2 8,8",
)

var center = svgPathGroup.center

svgPathGroup
   .translate(-center.x, -center.y)
   .scale(15.0)
   .rotate(45.0)
   .translate(center.x, center.y)
   .strokeStyle(Color.BLUE)
   .strokeWidth(10.0)
   .strokeCap("round")
   .strokeJoin("round")
```


Just as the SvgPath, after the initial creation of the group, all paths from the group can be draw using the onDraw method from the View.

```Kotlin
override fun onDraw(canvas: Canvas?) {
   if (canvas != null) {
       svgPathGroup.draw(canvas, paint)
   }
}
```