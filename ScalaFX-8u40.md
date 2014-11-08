This page is to help coordinate work on supporting JavaFX 8u40. Please discuss on [scalafx-dev](http://groups.google.com/group/scalafx-dev) group.

There are many new features and changes that will be introduced in JavaFX 8u40.  For instance, Dialogs and new controls like Spinner, ButtonBar, and TextFormatter. There are also new CSS and accessibility features. Early access releases of JavaFX 8u40 are [available](https://jdk8.java.net/download.html).

Branch [SFX8u40](https://github.com/scalafx/scalafx/tree/SFX8u40) was created off the `master` branch to support the work. Snapshot releases of ScalaFX 8u40 will be published periodically using version "8.0.40-SNAPSHOT". In SBT you can express the dependency as:

    "org.scalafx" %% "scalafx" % "8.0.40-SNAPSHOT"

##How to Help

There is significant work needed to add support to all feature introduced in 8u40. Help is really needed to make it happen. It can be done at three levels:

  1. Simplest thing is to just test features that are already implemented and [report issues](https://github.com/scalafx/scalafx/issues). You can use the 8.0.40-SNAPSHOT release for that.
  2. Correct existing code to reflect API changes in 8u40, add missing constructors, properties, or methods.
  3. Create wrappers and tests for new classes and enums. Template classes are provided [here](https://github.com/scalafx/scalafx/wiki/Basic-Template-for-Wrapping-Class).


Things to keep in mind for 2 and 3:

  * Follow branching policy outlined below.
  * Before you start working on a feature, please, enter it into issue tracker and assign yourself to it. It will help to avoid duplicate work and also keep track of work done.
  * Make sure that test pass before committing code.
  * Follow existing code style and approaches. This is important for consistency and ability to understand the code by others.
  * If you think that there are better ways of doing things, please first discuss them and get alignment from others on the [scalafx-dev](http://groups.google.com/group/scalafx-dev) group. Improvement to the way we do things are always needed.


##Branching Policy

New branch `SFX8u4` was created of the `master` branch to support ScalaFX 8u40 development. The branch will be merged into `master` once JavaFX 8u40 is released. Branching and merging will be similar to used so far:

  * Bug fixes and changes common to JavaFX 2 (Java 7) and ScalaFX 8 are committed on `SFX2` branch and merged into `master` branch.
  * Bug fixes and changes relevant only to released JavaFX 8 versions are committed on `master` branch and merged into `SFX8u40`.
  * Work on features only available in JavaFX 8u40 is committed to `SFX8u40`.
  * Once JavaFX 8 is released, branch `SFX8u40` will be merged into `master` and deleted.

##List of changes between JavaFX 8u25 and 8u40-b12

Below is a list of differences between current (as of time of writing) JavaFX release 8u25 (the same as 8u20) and current pre-release version of JavaFX 8u40-b12. The list was generated using [japicmp](https://github.com/siom79/japicmp) tool. Note that some of the new features like Spinner, SpinnerValueFactory, and some updatets to Node and related new Accessibility enums are already implemented in `SFX8u40`. Please always check the recent ScalaFX source code.


    java -jar japicmp-0.2.1.jar -n javafx-8.0_40-b12/jfxrt.jar -o javafx-8.0_25/jfxrt.jar -e "com.sun.*" -m

    Comparing javafx-8.0_25\jfxrt.jar with javafx-8.0_40-b12\jfxrt.jar:

    ***  MODIFIED CLASS: PUBLIC FINAL javafx.application.Platform
        +++  NEW METHOD: PUBLIC(+) javafx.beans.property.ReadOnlyBooleanProperty accessibilityActiveProperty()
        +++  NEW METHOD: PUBLIC(+) boolean isAccessibilityActive()
    +++  NEW CLASS: PUBLIC(+) javafx.css.StyleablePropertyFactory
        +++  NEW CONSTRUCTOR: PUBLIC(+) StyleablePropertyFactory(java.util.List)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createBooleanCssMetaData(java.lang.String, java.util.function.Function, boolean, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createBooleanCssMetaData(java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createBooleanCssMetaData(java.lang.String, java.util.function.Function, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createColorCssMetaData(java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createColorCssMetaData(java.lang.String, java.util.function.Function, javafx.scene.paint.Color)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createColorCssMetaData(java.lang.String, java.util.function.Function, javafx.scene.paint.Color, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createDurationCssMetaData(java.lang.String, java.util.function.Function, javafx.util.Duration)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createDurationCssMetaData(java.lang.String, java.util.function.Function, javafx.util.Duration, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createDurationCssMetaData(java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createEffectCssMetaData(java.lang.String, java.util.function.Function, javafx.scene.effect.Effect, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createEffectCssMetaData(java.lang.String, java.util.function.Function, javafx.scene.effect.Effect)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createEffectCssMetaData(java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createEnumCssMetaData(java.lang.Class, java.lang.String, java.util.function.Function, java.lang.Enum)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createEnumCssMetaData(java.lang.Class, java.lang.String, java.util.function.Function, java.lang.Enum, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createEnumCssMetaData(java.lang.Class, java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createFontCssMetaData(java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createFontCssMetaData(java.lang.String, java.util.function.Function, javafx.scene.text.Font)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createFontCssMetaData(java.lang.String, java.util.function.Function, javafx.scene.text.Font, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createInsetsCssMetaData(java.lang.String, java.util.function.Function, javafx.geometry.Insets, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createInsetsCssMetaData(java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createInsetsCssMetaData(java.lang.String, java.util.function.Function, javafx.geometry.Insets)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createPaintCssMetaData(java.lang.String, java.util.function.Function, javafx.scene.paint.Paint, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createPaintCssMetaData(java.lang.String, java.util.function.Function, javafx.scene.paint.Paint)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createPaintCssMetaData(java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createSizeCssMetaData(java.lang.String, java.util.function.Function, java.lang.Number, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createSizeCssMetaData(java.lang.String, java.util.function.Function, java.lang.Number)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createSizeCssMetaData(java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createStringCssMetaData(java.lang.String, java.util.function.Function, java.lang.String, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createStringCssMetaData(java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createStringCssMetaData(java.lang.String, java.util.function.Function, java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableBooleanProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, boolean, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableBooleanProperty(javafx.css.Styleable, java.lang.String, java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableBooleanProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableBooleanProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableColorProperty(javafx.css.Styleable, java.lang.String, java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableColorProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableColorProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, javafx.scene.paint.Color)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableColorProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, javafx.scene.paint.Color, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableDurationProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, javafx.util.Duration)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableDurationProperty(javafx.css.Styleable, java.lang.String, java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableDurationProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableDurationProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, javafx.util.Duration, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableEffectProperty(javafx.css.Styleable, java.lang.String, java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableEffectProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.lang.Class)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableEffectProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableEffectProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, javafx.scene.effect.Effect)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableEffectProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, javafx.scene.effect.Effect, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableEnumProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, java.lang.Class)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableEnumProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, java.lang.Class, java.lang.Enum)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableEnumProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, java.lang.Class, java.lang.Enum, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableFontProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, javafx.scene.text.Font)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableFontProperty(javafx.css.Styleable, java.lang.String, java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableFontProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, javafx.scene.text.Font, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableFontProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableInsetsProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableInsetsProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, javafx.geometry.Insets, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableInsetsProperty(javafx.css.Styleable, java.lang.String, java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableInsetsProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, javafx.geometry.Insets)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableNumberProperty(javafx.css.Styleable, java.lang.String, java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableNumberProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, java.lang.Number, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableNumberProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableNumberProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, java.lang.Number)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleablePaintProperty(javafx.css.Styleable, java.lang.String, java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleablePaintProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, javafx.scene.paint.Paint, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleablePaintProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, javafx.scene.paint.Paint)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleablePaintProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableStringProperty(javafx.css.Styleable, java.lang.String, java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableStringProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, java.lang.String, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableStringProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableStringProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableUrlProperty(javafx.css.Styleable, java.lang.String, java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableUrlProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableUrlProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, java.lang.String, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.StyleableProperty createStyleableUrlProperty(javafx.css.Styleable, java.lang.String, java.lang.String, java.util.function.Function, java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createUrlCssMetaData(java.lang.String, java.util.function.Function, java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createUrlCssMetaData(java.lang.String, java.util.function.Function, java.lang.String, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.css.CssMetaData createUrlCssMetaData(java.lang.String, java.util.function.Function)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.util.List getCssMetaData()
    ***  MODIFIED CLASS: PUBLIC javafx.css.StyleConverter
        +++  NEW METHOD: PUBLIC(+) javafx.css.StyleConverter getDurationConverter()
    ***! MODIFIED CLASS: PUBLIC javafx.embed.swing.SwingNode
        ***  MODIFIED METHOD: PUBLIC com.sun.javafx.geom.BaseBounds impl_computeGeomBounds(com.sun.javafx.geom.BaseBounds, com.sun.javafx.geom.transform.BaseTransform)
            +++  NEW ANNOTATION: java.lang.Deprecated
        ***  MODIFIED METHOD: PUBLIC java.lang.Object impl_processMXNode(com.sun.javafx.jmx.MXNodeAlgorithm, com.sun.javafx.jmx.MXNodeAlgorithmContext)
            +++  NEW ANNOTATION: java.lang.Deprecated
        ***  MODIFIED METHOD: PUBLIC void impl_updatePeer()
            +++  NEW ANNOTATION: java.lang.Deprecated
    +++  NEW ENUM: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction SHOW_TEXT_RANGE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction EXPAND
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction SET_TEXT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction SHOW_MENU
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction BLOCK_INCREMENT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction DECREMENT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction INCREMENT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction BLOCK_DECREMENT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction COLLAPSE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction SET_TEXT_SELECTION
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction FIRE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction SHOW_ITEM
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction SET_VALUE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction REQUEST_FOCUS
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAction SET_SELECTED_ITEMS
        +++  NEW METHOD: PUBLIC(+) javafx.scene.AccessibleAction valueOf(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) javafx.scene.AccessibleAction[] values()
    +++  NEW ENUM: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute ROW_INDEX
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute SUBMENU
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute TEXT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute ITEM_COUNT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute VALUE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute SELECTION_START
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute LINE_FOR_OFFSET
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute NODE_AT_POINT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute SELECTED_ITEMS
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute BOUNDS
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute ITEM_AT_INDEX
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute PARENT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute VISITED
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute INDEX
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute ROLE_DESCRIPTION
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute COLUMN_AT_INDEX
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute EXPANDED
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute FOCUS_ITEM
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute COLUMN_COUNT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute SELECTION_END
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute DISABLED
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute SELECTED
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute DATE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute VERTICAL_SCROLLBAR
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute ROW_COUNT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute ORIENTATION
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute COLUMN_INDEX
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute HORIZONTAL_SCROLLBAR
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute FOCUS_NODE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute TREE_ITEM_AT_INDEX
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute OVERFLOW_BUTTON
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute PARENT_MENU
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute MNEMONIC
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute LABELED_BY
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute HEADER
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute MULTIPLE_SELECTION
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute CARET_OFFSET
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute MAX_VALUE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute EDITABLE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute FOCUSED
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute CONTENTS
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute VISIBLE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute ROLE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute ACCELERATOR
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute BOUNDS_FOR_RANGE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute ROW_AT_INDEX
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute OFFSET_AT_POINT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute SCENE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute HELP
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute INDETERMINATE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute LINE_END
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute DISCLOSURE_LEVEL
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute TREE_ITEM_COUNT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute TREE_ITEM_PARENT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute LINE_START
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute MIN_VALUE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute FONT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute CHILDREN
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute CELL_AT_ROW_COLUMN
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleAttribute LEAF
        +++  NEW METHOD: PUBLIC(+) java.lang.Class getReturnType()
        +++  NEW METHOD: PUBLIC(+) javafx.scene.AccessibleAttribute valueOf(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) javafx.scene.AccessibleAttribute[] values()
    +++  NEW ENUM: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole DECREMENT_BUTTON
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole IMAGE_VIEW
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TREE_TABLE_CELL
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TABLE_COLUMN
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole MENU_BUTTON
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TEXT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TABLE_ROW
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole COMBO_BOX
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole SLIDER
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole PARENT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TABLE_VIEW
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole HYPERLINK
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole DATE_PICKER
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TEXT_AREA
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TAB_PANE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole MENU_ITEM
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole NODE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole SCROLL_PANE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TABLE_CELL
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TREE_ITEM
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole SPINNER
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole INCREMENT_BUTTON
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole MENU_BAR
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TOOLTIP
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole RADIO_MENU_ITEM
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole CHECK_BOX
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole PROGRESS_INDICATOR
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole SPLIT_MENU_BUTTON
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole LIST_VIEW
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole PAGE_ITEM
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole BUTTON
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TAB_ITEM
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TREE_TABLE_VIEW
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TOOL_BAR
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole PAGINATION
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TEXT_FIELD
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TREE_TABLE_ROW
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TREE_VIEW
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole CHECK_MENU_ITEM
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole PASSWORD_FIELD
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole SCROLL_BAR
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole LIST_ITEM
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole RADIO_BUTTON
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole THUMB
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TITLED_PANE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole MENU
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole CONTEXT_MENU
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole TOGGLE_BUTTON
        +++  NEW METHOD: PUBLIC(+) javafx.scene.AccessibleRole valueOf(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) javafx.scene.AccessibleRole[] values()
    ***  MODIFIED CLASS: PUBLIC FINAL javafx.scene.canvas.GraphicsContext
        +++  NEW METHOD: PUBLIC(+) javafx.scene.text.FontSmoothingType getFontSmoothingType()
        +++  NEW METHOD: PUBLIC(+) double[] getLineDashes()
        +++  NEW METHOD: PUBLIC(+) double getLineDashOffset()
        +++  NEW METHOD: PUBLIC(+) void setFontSmoothingType(javafx.scene.text.FontSmoothingType)
        +++  NEW METHOD: PUBLIC(+) void setLineDashes(double[])
        +++  NEW METHOD: PUBLIC(+) void setLineDashOffset(double)
    ***! MODIFIED CLASS: PUBLIC javafx.scene.chart.LineChart
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty axisSortingPolicyProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.chart.LineChart$SortingPolicy getAxisSortingPolicy()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setAxisSortingPolicy(javafx.scene.chart.LineChart$SortingPolicy)
    +++  NEW ENUM: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.chart.LineChart$SortingPolicy
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.chart.LineChart$SortingPolicy NONE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.chart.LineChart$SortingPolicy X_AXIS
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.chart.LineChart$SortingPolicy Y_AXIS
        +++  NEW METHOD: PUBLIC(+) javafx.scene.chart.LineChart$SortingPolicy valueOf(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) javafx.scene.chart.LineChart$SortingPolicy[] values()
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.Accordion
        +++  NEW CONSTRUCTOR: PUBLIC(+) Accordion(javafx.scene.control.TitledPane[])
    +++  NEW CLASS: PUBLIC(+) javafx.scene.control.Alert
        +++  NEW SUPERCLASS: javafx.scene.control.Dialog
        +++  NEW CONSTRUCTOR: PUBLIC(+) Alert(javafx.scene.control.Alert$AlertType, java.lang.String, javafx.scene.control.ButtonType[])
        +++  NEW CONSTRUCTOR: PUBLIC(+) Alert(javafx.scene.control.Alert$AlertType)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty alertTypeProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.Alert$AlertType getAlertType()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.collections.ObservableList getButtonTypes()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setAlertType(javafx.scene.control.Alert$AlertType)
    +++  NEW ENUM: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.Alert$AlertType
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.Alert$AlertType INFORMATION
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.Alert$AlertType CONFIRMATION
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.Alert$AlertType ERROR
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.Alert$AlertType NONE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.Alert$AlertType WARNING
        +++  NEW METHOD: PUBLIC(+) javafx.scene.control.Alert$AlertType valueOf(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) javafx.scene.control.Alert$AlertType[] values()
    +++  NEW CLASS: PUBLIC(+) javafx.scene.control.ButtonBar
        +++  NEW SUPERCLASS: javafx.scene.control.Control
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String BUTTON_ORDER_MAC_OS
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String BUTTON_ORDER_LINUX
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String BUTTON_ORDER_NONE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String BUTTON_ORDER_WINDOWS
        +++  NEW CONSTRUCTOR: PUBLIC(+) ButtonBar()
        +++  NEW CONSTRUCTOR: PUBLIC(+) ButtonBar(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.DoubleProperty buttonMinWidthProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.StringProperty buttonOrderProperty()
        +++  NEW METHOD: PUBLIC(+) javafx.scene.control.ButtonBar$ButtonData getButtonData(javafx.scene.Node)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) double getButtonMinWidth()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String getButtonOrder()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.collections.ObservableList getButtons()
        +++  NEW METHOD: PUBLIC(+) boolean isButtonUniformSize(javafx.scene.Node)
        +++  NEW METHOD: PUBLIC(+) void setButtonData(javafx.scene.Node, javafx.scene.control.ButtonBar$ButtonData)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setButtonMinWidth(double)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setButtonOrder(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) void setButtonUniformSize(javafx.scene.Node, boolean)
    +++  NEW ENUM: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData HELP
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData NO
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData LEFT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData YES
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData CANCEL_CLOSE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData OK_DONE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData NEXT_FORWARD
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData BACK_PREVIOUS
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData FINISH
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData OTHER
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData SMALL_GAP
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData BIG_GAP
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData APPLY
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData RIGHT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData HELP_2
        +++  NEW METHOD: PUBLIC(+) java.lang.String getTypeCode()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) boolean isCancelButton()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) boolean isDefaultButton()
        +++  NEW METHOD: PUBLIC(+) javafx.scene.control.ButtonBar$ButtonData valueOf(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) javafx.scene.control.ButtonBar$ButtonData[] values()
    ***! MODIFIED CLASS: PUBLIC ABSTRACT javafx.scene.control.ButtonBase
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
    +++  NEW CLASS: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonType
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonType NO
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonType YES
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonType APPLY
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonType CANCEL
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonType NEXT
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonType CLOSE
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonType OK
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonType PREVIOUS
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonType FINISH
        +++  NEW CONSTRUCTOR: PUBLIC(+) ButtonType(java.lang.String, javafx.scene.control.ButtonBar$ButtonData)
        +++  NEW CONSTRUCTOR: PUBLIC(+) ButtonType(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.ButtonBar$ButtonData getButtonData()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String getText()
        +++  NEW METHOD: PUBLIC(+) java.lang.String toString()
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.CheckBox
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.ChoiceBox
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    +++  NEW CLASS: PUBLIC(+) javafx.scene.control.ChoiceDialog
        +++  NEW SUPERCLASS: javafx.scene.control.Dialog
        +++  NEW CONSTRUCTOR: PUBLIC(+) ChoiceDialog(java.lang.Object, java.util.Collection)
        +++  NEW CONSTRUCTOR: PUBLIC(+) ChoiceDialog(java.lang.Object, java.lang.Object[])
        +++  NEW CONSTRUCTOR: PUBLIC(+) ChoiceDialog()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.Object getDefaultChoice()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.collections.ObservableList getItems()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.Object getSelectedItem()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ReadOnlyObjectProperty selectedItemProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setSelectedItem(java.lang.Object)
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.ComboBox
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC ABSTRACT javafx.scene.control.ComboBoxBase
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC ABSTRACT javafx.scene.control.Control
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.DatePicker
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    +++  NEW CLASS: PUBLIC(+) javafx.scene.control.Dialog
        +++  NEW INTERFACE: javafx.event.EventTarget
        +++  NEW CONSTRUCTOR: PUBLIC(+) Dialog()
        +++  NEW METHOD: PUBLIC(+) javafx.event.EventDispatchChain buildEventDispatchChain(javafx.event.EventDispatchChain)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void close()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.StringProperty contentTextProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty dialogPaneProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String getContentText()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.DialogPane getDialogPane()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.Node getGraphic()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String getHeaderText()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) double getHeight()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.stage.Modality getModality()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.event.EventHandler getOnCloseRequest()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.event.EventHandler getOnHidden()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.event.EventHandler getOnHiding()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.event.EventHandler getOnShowing()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.event.EventHandler getOnShown()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.stage.Window getOwner()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.Object getResult()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.util.Callback getResultConverter()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String getTitle()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) double getWidth()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) double getX()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) double getY()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty graphicProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.StringProperty headerTextProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ReadOnlyDoubleProperty heightProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void hide()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void initModality(javafx.stage.Modality)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void initOwner(javafx.stage.Window)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void initStyle(javafx.stage.StageStyle)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) boolean isResizable()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) boolean isShowing()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty onCloseRequestProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty onHiddenProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty onHidingProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty onShowingProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty onShownProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.BooleanProperty resizableProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty resultConverterProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty resultProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setContentText(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setDialogPane(javafx.scene.control.DialogPane)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setGraphic(javafx.scene.Node)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setHeaderText(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setHeight(double)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setOnCloseRequest(javafx.event.EventHandler)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setOnHidden(javafx.event.EventHandler)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setOnHiding(javafx.event.EventHandler)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setOnShowing(javafx.event.EventHandler)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setOnShown(javafx.event.EventHandler)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setResizable(boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setResult(java.lang.Object)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setResultConverter(javafx.util.Callback)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setTitle(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setWidth(double)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setX(double)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setY(double)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void show()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.util.Optional showAndWait()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ReadOnlyBooleanProperty showingProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.StringProperty titleProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ReadOnlyDoubleProperty widthProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ReadOnlyDoubleProperty xProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ReadOnlyDoubleProperty yProperty()
    +++! NEW CLASS: PUBLIC(+) javafx.scene.control.DialogEvent
        +++  NEW SUPERCLASS: javafx.event.Event
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.event.EventType DIALOG_SHOWING
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.event.EventType DIALOG_HIDDEN
        +++! NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.event.EventType ANY
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.event.EventType DIALOG_CLOSE_REQUEST
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.event.EventType DIALOG_SHOWN
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.event.EventType DIALOG_HIDING
        +++  NEW CONSTRUCTOR: PUBLIC(+) DialogEvent(javafx.scene.control.Dialog, javafx.event.EventType)
        +++  NEW METHOD: PUBLIC(+) javafx.scene.control.DialogEvent copyFor(java.lang.Object, javafx.event.EventTarget)
        +++  NEW METHOD: PUBLIC(+) javafx.event.Event copyFor(java.lang.Object, javafx.event.EventTarget)
        +++  NEW METHOD: PUBLIC(+) javafx.scene.control.DialogEvent copyFor(java.lang.Object, javafx.event.EventTarget, javafx.event.EventType)
        +++  NEW METHOD: PUBLIC(+) javafx.event.EventType getEventType()
        +++  NEW METHOD: PUBLIC(+) java.lang.String toString()
    +++  NEW CLASS: PUBLIC(+) javafx.scene.control.DialogPane
        +++  NEW SUPERCLASS: javafx.scene.layout.Pane
        +++  NEW CONSTRUCTOR: PUBLIC(+) DialogPane()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty contentProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.StringProperty contentTextProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty expandableContentProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.BooleanProperty expandedProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.collections.ObservableList getButtonTypes()
        +++  NEW METHOD: PUBLIC(+) java.util.List getClassCssMetaData()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.Node getContent()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String getContentText()
        +++  NEW METHOD: PUBLIC(+) java.util.List getCssMetaData()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.Node getExpandableContent()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.Node getGraphic()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.Node getHeader()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String getHeaderText()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty graphicProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty headerProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.StringProperty headerTextProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) boolean isExpanded()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.Node lookupButton(javafx.scene.control.ButtonType)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setContent(javafx.scene.Node)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setContentText(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setExpandableContent(javafx.scene.Node)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setExpanded(boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setGraphic(javafx.scene.Node)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setHeader(javafx.scene.Node)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setHeaderText(java.lang.String)
        +++  NEW ANNOTATION: javafx.beans.DefaultProperty
            +++  NEW ELEMENT: value=buttonTypes (+)
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.Hyperlink
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.ListCell
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.ListView
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***  MODIFIED CLASS: PUBLIC javafx.scene.control.Menu
        +++  NEW CONSTRUCTOR: PUBLIC(+) Menu(java.lang.String, javafx.scene.Node, javafx.scene.control.MenuItem[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.MenuBar
        +++  NEW CONSTRUCTOR: PUBLIC(+) MenuBar(javafx.scene.control.Menu[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.MenuButton
        +++  NEW CONSTRUCTOR: PUBLIC(+) MenuButton(java.lang.String, javafx.scene.Node, javafx.scene.control.MenuItem[])
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
    ***  MODIFIED CLASS: PUBLIC javafx.scene.control.MenuItem
        ***  MODIFIED METHOD: PUBLIC javafx.scene.Node impl_styleableGetNode()
            +++  NEW ANNOTATION: java.lang.Deprecated
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.PasswordField
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.PopupControl$CSSBridge
        ***! MODIFIED SUPERCLASS: javafx.scene.layout.Pane (<- javafx.scene.Group)
        ***  MODIFIED METHOD: PUBLIC java.util.List impl_getAllParentStylesheets()
            +++  NEW ANNOTATION: java.lang.Deprecated
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.ProgressBar
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.ProgressIndicator
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.RadioButton
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.ScrollBar
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.ScrollPane
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) double getMinViewportHeight()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) double getMinViewportWidth()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.DoubleProperty minViewportHeightProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.DoubleProperty minViewportWidthProperty()
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setMinViewportHeight(double)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setMinViewportWidth(double)
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.Slider
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    +++  NEW CLASS: PUBLIC(+) javafx.scene.control.Spinner
        +++  NEW SUPERCLASS: javafx.scene.control.Control
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String STYLE_CLASS_ARROWS_ON_LEFT_VERTICAL
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String STYLE_CLASS_SPLIT_ARROWS_VERTICAL
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String STYLE_CLASS_ARROWS_ON_RIGHT_HORIZONTAL
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String STYLE_CLASS_ARROWS_ON_LEFT_HORIZONTAL
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String STYLE_CLASS_SPLIT_ARROWS_HORIZONTAL
        +++  NEW CONSTRUCTOR: PUBLIC(+) Spinner(int, int, int, int)
        +++  NEW CONSTRUCTOR: PUBLIC(+) Spinner(javafx.scene.control.SpinnerValueFactory)
        +++  NEW CONSTRUCTOR: PUBLIC(+) Spinner(int, int, int)
        +++  NEW CONSTRUCTOR: PUBLIC(+) Spinner(double, double, double)
        +++  NEW CONSTRUCTOR: PUBLIC(+) Spinner(javafx.collections.ObservableList)
        +++  NEW CONSTRUCTOR: PUBLIC(+) Spinner()
        +++  NEW CONSTRUCTOR: PUBLIC(+) Spinner(double, double, double, double)
        +++  NEW METHOD: PUBLIC(+) void decrement()
        +++  NEW METHOD: PUBLIC(+) void decrement(int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.BooleanProperty editableProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ReadOnlyObjectProperty editorProperty()
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.TextField getEditor()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.Object getValue()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.SpinnerValueFactory getValueFactory()
        +++  NEW METHOD: PUBLIC(+) void increment(int)
        +++  NEW METHOD: PUBLIC(+) void increment()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) boolean isEditable()
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setEditable(boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setValueFactory(javafx.scene.control.SpinnerValueFactory)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty valueFactoryProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ReadOnlyObjectProperty valueProperty()
    +++  NEW CLASS: PUBLIC(+) ABSTRACT(+) javafx.scene.control.SpinnerValueFactory
        +++  NEW CONSTRUCTOR: PUBLIC(+) SpinnerValueFactory()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty converterProperty()
        +++  NEW METHOD: PUBLIC(+) ABSTRACT(+) void decrement(int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.util.StringConverter getConverter()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.Object getValue()
        +++  NEW METHOD: PUBLIC(+) ABSTRACT(+) void increment(int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) boolean isWrapAround()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setConverter(javafx.util.StringConverter)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setValue(java.lang.Object)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setWrapAround(boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty valueProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.BooleanProperty wrapAroundProperty()
    +++  NEW CLASS: PUBLIC(+) javafx.scene.control.SpinnerValueFactory$DoubleSpinnerValueFactory
        +++  NEW SUPERCLASS: javafx.scene.control.SpinnerValueFactory
        +++  NEW CONSTRUCTOR: PUBLIC(+) SpinnerValueFactory$DoubleSpinnerValueFactory(double, double)
        +++  NEW CONSTRUCTOR: PUBLIC(+) SpinnerValueFactory$DoubleSpinnerValueFactory(double, double, double)
        +++  NEW CONSTRUCTOR: PUBLIC(+) SpinnerValueFactory$DoubleSpinnerValueFactory(double, double, double, double)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.DoubleProperty amountToStepByProperty()
        +++  NEW METHOD: PUBLIC(+) void decrement(int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) double getAmountToStepBy()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) double getMax()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) double getMin()
        +++  NEW METHOD: PUBLIC(+) void increment(int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.DoubleProperty maxProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.DoubleProperty minProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setAmountToStepBy(double)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setMax(double)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setMin(double)
    +++  NEW CLASS: PUBLIC(+) javafx.scene.control.SpinnerValueFactory$IntegerSpinnerValueFactory
        +++  NEW SUPERCLASS: javafx.scene.control.SpinnerValueFactory
        +++  NEW CONSTRUCTOR: PUBLIC(+) SpinnerValueFactory$IntegerSpinnerValueFactory(int, int, int)
        +++  NEW CONSTRUCTOR: PUBLIC(+) SpinnerValueFactory$IntegerSpinnerValueFactory(int, int)
        +++  NEW CONSTRUCTOR: PUBLIC(+) SpinnerValueFactory$IntegerSpinnerValueFactory(int, int, int, int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.IntegerProperty amountToStepByProperty()
        +++  NEW METHOD: PUBLIC(+) void decrement(int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) int getAmountToStepBy()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) int getMax()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) int getMin()
        +++  NEW METHOD: PUBLIC(+) void increment(int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.IntegerProperty maxProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.IntegerProperty minProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setAmountToStepBy(int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setMax(int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setMin(int)
    +++  NEW CLASS: PUBLIC(+) javafx.scene.control.SpinnerValueFactory$ListSpinnerValueFactory
        +++  NEW SUPERCLASS: javafx.scene.control.SpinnerValueFactory
        +++  NEW CONSTRUCTOR: PUBLIC(+) SpinnerValueFactory$ListSpinnerValueFactory(javafx.collections.ObservableList)
        +++  NEW METHOD: PUBLIC(+) void decrement(int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.collections.ObservableList getItems()
        +++  NEW METHOD: PUBLIC(+) void increment(int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty itemsProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setItems(javafx.collections.ObservableList)
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.SplitMenuButton
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.SplitPane
        +++  NEW CONSTRUCTOR: PUBLIC(+) SplitPane(javafx.scene.Node[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.Tab
        +++  NEW CONSTRUCTOR: PUBLIC(+) Tab(java.lang.String, javafx.scene.Node)
        ---! REMOVED METHOD: PUBLIC(-) boolean equals(java.lang.Object)
        ---! REMOVED METHOD: PUBLIC(-) int hashCode()
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.TableCell
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.TableRow
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.TableView
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC STATIC javafx.scene.control.TableView$TableViewFocusModel
        +++  NEW METHOD: PUBLIC(+) void focusNext()
        +++  NEW METHOD: PUBLIC(+) void focusPrevious()
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.TabPane
        +++  NEW CONSTRUCTOR: PUBLIC(+) TabPane(javafx.scene.control.Tab[])
        +++  NEW METHOD: PUBLIC(+) javafx.scene.Node lookup(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) java.util.Set lookupAll(java.lang.String)
    +++  NEW CLASS: PUBLIC(+) javafx.scene.control.TextFormatter
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.util.StringConverter IDENTITY_STRING_CONVERTER
        +++  NEW CONSTRUCTOR: PUBLIC(+) TextFormatter(javafx.util.StringConverter, java.lang.Object)
        +++  NEW CONSTRUCTOR: PUBLIC(+) TextFormatter(javafx.util.StringConverter)
        +++  NEW CONSTRUCTOR: PUBLIC(+) TextFormatter(java.util.function.UnaryOperator)
        +++  NEW CONSTRUCTOR: PUBLIC(+) TextFormatter(javafx.util.StringConverter, java.lang.Object, java.util.function.UnaryOperator)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.util.function.UnaryOperator getFilter()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.Object getValue()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.util.StringConverter getValueConverter()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setValue(java.lang.Object)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty valueProperty()
    +++  NEW CLASS: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.TextFormatter$Change
        +++  NEW METHOD: PUBLIC(+) javafx.scene.control.TextFormatter$Change clone()
        +++  NEW METHOD: PUBLIC(+) java.lang.Object clone()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) int getAnchor()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) int getCaretPosition()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.Control getControl()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) int getControlAnchor()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) int getControlCaretPosition()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String getControlNewText()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String getControlText()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) int getRangeEnd()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) int getRangeStart()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.IndexRange getSelection()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String getText()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) boolean isAdded()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) boolean isContentChange()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) boolean isDeleted()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) boolean isReplaced()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void selectRange(int, int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setAnchor(int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setCaretPosition(int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setRange(int, int)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setText(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) java.lang.String toString()
    ***! MODIFIED CLASS: PUBLIC ABSTRACT javafx.scene.control.TextInputControl
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void cancelEdit()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void commitValue()
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.TextFormatter getTextFormatter()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) boolean isRedoable()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) boolean isUndoable()
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void redo()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ReadOnlyBooleanProperty redoableProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setTextFormatter(javafx.scene.control.TextFormatter)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty textFormatterProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void undo()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ReadOnlyBooleanProperty undoableProperty()
    +++  NEW CLASS: PUBLIC(+) javafx.scene.control.TextInputDialog
        +++  NEW SUPERCLASS: javafx.scene.control.Dialog
        +++  NEW CONSTRUCTOR: PUBLIC(+) TextInputDialog(java.lang.String)
        +++  NEW CONSTRUCTOR: PUBLIC(+) TextInputDialog()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String getDefaultValue()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.TextField getEditor()
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.TitledPane
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.ToggleButton
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***  MODIFIED CLASS: PUBLIC javafx.scene.control.ToggleGroup
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.collections.ObservableMap getProperties()
        +++  NEW METHOD: PUBLIC(+) java.lang.Object getUserData()
        +++  NEW METHOD: PUBLIC(+) boolean hasProperties()
        +++  NEW METHOD: PUBLIC(+) void setUserData(java.lang.Object)
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.TreeCell
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC STATIC javafx.scene.control.TreeItem$TreeModificationEvent
        ---! REMOVED CONSTRUCTOR: PUBLIC(-) TreeItem$TreeModificationEvent(javafx.event.EventType, javafx.scene.control.TreeItem, java.util.List, java.util.List)
        +++  NEW CONSTRUCTOR: PUBLIC(+) TreeItem$TreeModificationEvent(javafx.event.EventType, javafx.scene.control.TreeItem, java.util.List, java.util.List, javafx.collections.ListChangeListener$Change)
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.TreeTableCell
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.TreeTableRow
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.TreeTableView
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC STATIC javafx.scene.control.TreeTableView$TreeTableViewFocusModel
        +++  NEW METHOD: PUBLIC(+) void focusNext()
        +++  NEW METHOD: PUBLIC(+) void focusPrevious()
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.TreeView
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***  MODIFIED CLASS: PUBLIC javafx.scene.input.PickResult
        +++  NEW CONSTRUCTOR: PUBLIC(+) PickResult(javafx.scene.Node, javafx.geometry.Point3D, double, int, javafx.geometry.Point3D, javafx.geometry.Point2D)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.geometry.Point3D getIntersectedNormal()
    ***! MODIFIED CLASS: PUBLIC javafx.scene.layout.Region
        +++  NEW METHOD: PUBLIC(+) java.lang.String getUserAgentStylesheet()
    ***! MODIFIED CLASS: PUBLIC javafx.scene.media.MediaView
        ***  MODIFIED METHOD: PUBLIC void impl_transformsChanged()
            +++  NEW ANNOTATION: java.lang.Deprecated
    ***! MODIFIED CLASS: PUBLIC ABSTRACT javafx.scene.Node
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty accessibleHelpProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty accessibleRoleDescriptionProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty accessibleRoleProperty()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty accessibleTextProperty()
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String getAccessibleHelp()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.AccessibleRole getAccessibleRole()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String getAccessibleRoleDescription()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) java.lang.String getAccessibleText()
        +++  NEW METHOD: PUBLIC(+) javafx.geometry.Point3D localToScene(javafx.geometry.Point3D, boolean)
        +++  NEW METHOD: PUBLIC(+) javafx.geometry.Point2D localToScene(double, double, boolean)
        +++  NEW METHOD: PUBLIC(+) javafx.geometry.Point3D localToScene(double, double, double, boolean)
        +++  NEW METHOD: PUBLIC(+) javafx.geometry.Point2D localToScene(javafx.geometry.Point2D, boolean)
        +++  NEW METHOD: PUBLIC(+) javafx.geometry.Bounds localToScene(javafx.geometry.Bounds, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void notifyAccessibleAttributeChanged(javafx.scene.AccessibleAttribute)
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) javafx.geometry.Bounds sceneToLocal(javafx.geometry.Bounds, boolean)
        +++  NEW METHOD: PUBLIC(+) javafx.geometry.Point2D sceneToLocal(javafx.geometry.Point2D, boolean)
        +++  NEW METHOD: PUBLIC(+) javafx.geometry.Point2D sceneToLocal(double, double, boolean)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setAccessibleHelp(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setAccessibleRole(javafx.scene.AccessibleRole)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setAccessibleRoleDescription(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setAccessibleText(java.lang.String)
    ***! MODIFIED CLASS: PUBLIC ABSTRACT javafx.scene.Parent
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.Scene
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.collections.ObservableMap getProperties()
        +++  NEW METHOD: PUBLIC(+) java.lang.Object getUserData()
        +++  NEW METHOD: PUBLIC(+) boolean hasProperties()
        +++  NEW METHOD: PUBLIC(+) void setUserData(java.lang.Object)
    ***! MODIFIED CLASS: PUBLIC javafx.scene.shape.TriangleMesh
        +++  NEW CONSTRUCTOR: PUBLIC(+) TriangleMesh(javafx.scene.shape.VertexFormat)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) int getNormalElementSize()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.collections.ObservableFloatArray getNormals()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.shape.VertexFormat getVertexFormat()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setVertexFormat(javafx.scene.shape.VertexFormat)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty vertexFormatProperty()
    ***! MODIFIED CLASS: PUBLIC (<- PACKAGE_PROTECTED) FINAL (<- NON_FINAL) javafx.scene.shape.VertexFormat
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.shape.VertexFormat POINT_NORMAL_TEXCOORD
        +++  NEW FIELD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.shape.VertexFormat POINT_TEXCOORD
        +++  NEW METHOD: PUBLIC(+) int getNormalIndexOffset()
        +++  NEW METHOD: PUBLIC(+) int getPointIndexOffset()
        +++  NEW METHOD: PUBLIC(+) int getTexCoordIndexOffset()
        +++  NEW METHOD: PUBLIC(+) int getVertexIndexSize()
        +++  NEW METHOD: PUBLIC(+) java.lang.String toString()
    ***! MODIFIED CLASS: PUBLIC javafx.scene.text.Text
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.text.TextFlow
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***  MODIFIED CLASS: PUBLIC javafx.stage.Window
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.collections.ObservableMap getProperties()
        +++  NEW METHOD: PUBLIC(+) java.lang.Object getUserData()
        +++  NEW METHOD: PUBLIC(+) boolean hasProperties()
        +++  NEW METHOD: PUBLIC(+) void setUserData(java.lang.Object)
    ***! MODIFIED CLASS: PUBLIC javafx.util.converter.DateStringConverter
        +++  NEW CONSTRUCTOR: PUBLIC(+) DateStringConverter(int)
        +++  NEW CONSTRUCTOR: PUBLIC(+) DateStringConverter(java.util.Locale, int)
    ***! MODIFIED CLASS: PUBLIC javafx.util.converter.DateTimeStringConverter
        +++  NEW CONSTRUCTOR: PUBLIC(+) DateTimeStringConverter(int, int)
        +++  NEW CONSTRUCTOR: PUBLIC(+) DateTimeStringConverter(java.util.Locale, int, int)
    +++  NEW CLASS: PUBLIC(+) javafx.util.converter.LocalDateStringConverter
        +++  NEW SUPERCLASS: javafx.util.StringConverter
        +++  NEW CONSTRUCTOR: PUBLIC(+) LocalDateStringConverter(java.time.format.FormatStyle, java.util.Locale, java.time.chrono.Chronology)
        +++  NEW CONSTRUCTOR: PUBLIC(+) LocalDateStringConverter(java.time.format.DateTimeFormatter, java.time.format.DateTimeFormatter)
        +++  NEW CONSTRUCTOR: PUBLIC(+) LocalDateStringConverter(java.time.format.FormatStyle)
        +++  NEW CONSTRUCTOR: PUBLIC(+) LocalDateStringConverter()
        +++  NEW METHOD: PUBLIC(+) java.lang.Object fromString(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) java.lang.String toString(java.lang.Object)
        +++  NEW METHOD: PUBLIC(+) java.lang.String toString(java.time.LocalDate)
    +++  NEW CLASS: PUBLIC(+) javafx.util.converter.LocalDateTimeStringConverter
        +++  NEW SUPERCLASS: javafx.util.StringConverter
        +++  NEW CONSTRUCTOR: PUBLIC(+) LocalDateTimeStringConverter()
        +++  NEW CONSTRUCTOR: PUBLIC(+) LocalDateTimeStringConverter(java.time.format.DateTimeFormatter, java.time.format.DateTimeFormatter)
        +++  NEW CONSTRUCTOR: PUBLIC(+) LocalDateTimeStringConverter(java.time.format.FormatStyle, java.time.format.FormatStyle)
        +++  NEW CONSTRUCTOR: PUBLIC(+) LocalDateTimeStringConverter(java.time.format.FormatStyle, java.time.format.FormatStyle, java.util.Locale, java.time.chrono.Chronology)
        +++  NEW METHOD: PUBLIC(+) java.lang.Object fromString(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) java.lang.String toString(java.lang.Object)
        +++  NEW METHOD: PUBLIC(+) java.lang.String toString(java.time.LocalDateTime)
    +++  NEW CLASS: PUBLIC(+) javafx.util.converter.LocalTimeStringConverter
        +++  NEW SUPERCLASS: javafx.util.StringConverter
        +++  NEW CONSTRUCTOR: PUBLIC(+) LocalTimeStringConverter(java.time.format.DateTimeFormatter, java.time.format.DateTimeFormatter)
        +++  NEW CONSTRUCTOR: PUBLIC(+) LocalTimeStringConverter()
        +++  NEW CONSTRUCTOR: PUBLIC(+) LocalTimeStringConverter(java.time.format.FormatStyle)
        +++  NEW CONSTRUCTOR: PUBLIC(+) LocalTimeStringConverter(java.time.format.FormatStyle, java.util.Locale)
        +++  NEW METHOD: PUBLIC(+) java.lang.Object fromString(java.lang.String)
        +++  NEW METHOD: PUBLIC(+) java.lang.String toString(java.time.LocalTime)
        +++  NEW METHOD: PUBLIC(+) java.lang.String toString(java.lang.Object)
    ***! MODIFIED CLASS: PUBLIC javafx.util.converter.TimeStringConverter
        +++  NEW CONSTRUCTOR: PUBLIC(+) TimeStringConverter(int)
        +++  NEW CONSTRUCTOR: PUBLIC(+) TimeStringConverter(java.util.Locale, int)
