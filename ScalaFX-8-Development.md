There are significant changes between JavaFX 2.2.+ and upcoming JavaFX 8. 
This page is intended to summarize information about porting effort to Java 8; work on ScalaFX 8.

Code ScalaFX 8 is being developed on branch [SFX-8](https://github.com/scalafx/scalafx/tree/SFX-8).

## Status

As of 2014-06-07:

 * All tests are passing.
 * Most of the demos work (e.g. `scalafx.HelloScalaFX`). 
   Only two demos are known to fail: `scalafx.ColorfulCircles` and `scalafx.SimpleColorfulCircles` (Issue #69). 
   Please report if you fond some others. It is not clear yet if it is ScalaFX or JavaFX bug.
 * Implemented wrappers for the new 3D functionality + demos (see below) 
 * [ScalaFX 8 releases are in Maven Central](http://search.maven.org/#search|ga|1|scalafx) look for v.8.+. 
 * Snapshot builds are published on Sonatype.

## Requirements

 * *Build system*: SBT 0.13.5
 * *Scala*: 2.10.4 or 2.11.1
 * *Java*: 1.8.0

SBT is used to build ScalaFX8. 
To properly work with latest builds of Java 8, Scala 2.10.2 is required. 
That in turn requires SBT v.0.13 (SBT 0.12.+ uses internally Scala 2.9.+ and has problems with some Java 8 byte-code).

## Priorities

1. Keep in sync, where possible, with the `default` ScalaFX 1.0 branch. Features common to 1.0 and 8.0 are done on 1.0 to avoid back-porting. 
1. Correct existing wrappers to accommodate changes in JavaFX 8
1. Add wrappers for the new JavaFX 8 functionality

## ScalaFX 8 Demos

[Simple3DBoxApp](https://github.com/scalafx/scalafx/blob/SFX-8/scalafx-demos/src/main/scala/scalafx/graphics3d/Simple3DBoxApp.scala) 
shows simple wire-frame box (triangular frame).
 
![demo-scalafx.graphics3d.Simple3DBoxApp](https://github.com/scalafx/scalafx.github.io/raw/master/images/demo-scalafx.graphics3d.Simple3DBoxApp.png)

[SphereAndBoxDemo](https://github.com/scalafx/scalafx/raw/SFX-8/scalafx-demos/src/main/scala/scalafx/graphics3d/SphereAndBoxDemo.scala) 
shows a solid box and a sphere with specular and diffused light effect. User can drag mouse over the scene to rotate the view.

![demo-scalafx.graphics3d.SphereAndBoxDemo](https://github.com/scalafx/scalafx.github.io/raw/master/images/demo-scalafx.graphics3d.SphereAndBoxDemo.png)

[PickingDemo](https://github.com/scalafx/scalafx/blob/SFX-8/scalafx-demos/src/main/scala/scalafx/graphics3d/PickingDemo.scala) 
shows how to retrieve 3D location of a click on a 3D scene. 
In the demo a gold marker is placed when user click on a 3D object in the scene.

[![PickingDemo Video](http://img.youtube.com/vi/0WF07SRn1M8/0.jpg)](http://www.youtube.com/watch?v=0WF07SRn1M8)



[TriangleMeshDemo](https://github.com/scalafx/scalafx/blob/SFX-8/scalafx-demos/src/main/scala/scalafx/graphics3d/TriangleMeshDemo.scala)  
demonstrates use of TriangleMesh and creation of custom shapes.

![demo-scalafx.graphics3d.TriangleMeshDemo](https://github.com/scalafx/scalafx.github.io/raw/master/images/demo-scalafx.graphics3d.TriangleMeshDemo.png)
 
## FAQ

### What happen to builders?

Builders are deprecated in JavaFX 8. 
See some more info JavaFX Forum: [Any idea why builders are deprecated in JavaFX 8 ?](https://forums.oracle.com/thread/2544323)

### 3D Demos show blank window / "WARNING: System can't support ConditionalFeature.SCENE3D"

JavaFX does not support certain graphic cards on certain graphic system. 
You can find some more details on Oracle's website: 
[JavaFX 2 Certified System Configurations](http://www.oracle.com/technetwork/java/javafx/downloads/supportedconfigurations-1506746.html)

## Missing Wrappers

JavaFX 8 added and modified many classes and methods. Some are already wrapped in ScalaFX 8. 
Some wrappers still need to be created. Help with adding those wrappers is needed. 
Below is a list of missing ones, it may be incomplete. Please add to the list if you see something missing.


  * [javafx.collections](http://docs.oracle.com/javase/8/javafx/api/javafx/collections/package-summary.html)
    * ModifiableObservableListBase
  * [javafx.collections.transformation](http://docs.oracle.com/javase/8/javafx/api/javafx/collections/transformation/package-summary.html)
    * FilteredList
    * SortedList
    * TransformationList
  * [javafx.concurrent](http://docs.oracle.com/javase/8/javafx/api/javafx/concurrent/package-summary.html)
    * ScheduledService
  * [Javafx.css](http://docs.oracle.com/javase/8/javafx/api/javafx/css/package-frame.html)
    * CssMetaData
    * FontCssMetaData
    * ParsedValue
    * SimpleStyleableBooleanProperty
    * SimpleStyleableDoubleProperty
    * SimpleStyleableFloatProperty
    * SimpleStyleableIntegerProperty
    * SimpleStyleableLongProperty
    * SimpleStyleableObjectProperty
    * SimpleStyleableStringProperty
    * Styleable
    * StyleableBooleanProperty
    * StyleableDoubleProperty
    * StyleableFloatProperty
    * StyleableIntegerProperty
    * StyleableLongProperty
    * StyleableObjectProperty
    * StyleableProperty
    * StyleableStringProperty
    * StyleConverter
    * StyleOrigin
  * [javafx.event](http://docs.oracle.com/javase/8/javafx/api/javafx/event/package-frame.html)
    * WeakEventHandler
  * [javafx.scene.control.cell](http://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/cell/package-frame.html)
    * CheckBoxTreeTableCell
    * ChoiceBoxTreeTableCell.
    * ComboBoxTreeTableCell
    * ProgressBarTreeTableCell
    * TextFieldTreeTableCell
    * TreeItemPropertyValueFactory
  * [javafx.scene.control](http://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/package-frame.html)
    * DateCell
    * DatePicker
    * PopupControl.CSSBridge
    * ResizeFeaturesBase
    * ScrollToEvent
    * SortEvent
    * TableFocusModel
    * TablePositionBase
    * TableSelectionModel
    * TreeSortMode
    * TreeTableCell
    * TreeTableColumn.CellDataFeatures
    * TreeTableColumn.CellEditEvent
    * TreeTableColumn
    * TreeTablePosition
    * TreeTableRow
    * TreeTableView
    * TreeTableView.EditEvent
    * TreeTableView.ResizeFeatures
    * TreeTableView.TreeTableViewFocusModel
    * TreeTableView.TreeTableViewSelectionModel
  * [javafx.scene.shape](http://docs.oracle.com/javase/8/javafx/api/javafx/scene/shape/package-frame.html)
    * ObservableFaceArray
  * javafx.beans.NamedArg annotation?