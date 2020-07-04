This page is to help coordinate work on supporting JavaFX 8u40. Please discuss on [scalafx-dev](http://groups.google.com/group/scalafx-dev) group.

There are many new features and changes that will be introduced in JavaFX 8u40.  For instance, Dialogs and new controls like Spinner, ButtonBar, and TextFormatter. There are also new CSS and accessibility features. Early access releases of JavaFX 8u40 are [available](https://jdk8.java.net/download.html).

Branch [SFX8u40](https://github.com/scalafx/scalafx/tree/SFX8u40) was created off the `master` branch to support the work. Snapshot releases of ScalaFX 8u40 will be published periodically using version "8.0.40-SNAPSHOT". In SBT you can express the dependency as:

    "org.scalafx" %% "scalafx" % "8.0.40-SNAPSHOT"

## How to Help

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


## Branching Policy

New branch `SFX8u4` was created of the `master` branch to support ScalaFX 8u40 development. The branch will be merged into `master` once JavaFX 8u40 is released. Branching and merging will be similar to used so far:

  * Bug fixes and changes common to JavaFX 2 (Java 7) and ScalaFX 8 are committed on `SFX2` branch and merged into `master` branch.
  * Bug fixes and changes relevant only to released JavaFX 8 versions are committed on `master` branch and merged into `SFX8u40`.
  * Work on features only available in JavaFX 8u40 is committed to `SFX8u40`.
  * Once JavaFX 8 is released, branch `SFX8u40` will be merged into `master` and deleted.

## List of changes between JavaFX 8u25 and 8u40-b18

Below is a list of differences between current (as of time of writing) JavaFX release 8u25 (the same as 8u20) and current pre-release version of JavaFX 8u40-b12. The list was generated using [japicmp](https://github.com/siom79/japicmp) tool. Note that some of the new features like Spinner, SpinnerValueFactory, and some updates to Node and related new Accessibility enums are already implemented in `SFX8u40` and removed from the list. Please always check the recent ScalaFX source code for up to date status.


    java -jar japicmp-0.2.1.jar -n javafx-8.0_40-b18/jfxrt.jar -o javafx-8.0_25/jfxrt.jar -e "com.sun.*" -m

    Comparing javafx-8.0_25\jfxrt.jar with javafx-8.0_40-b12\jfxrt.jar:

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
    ...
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
    ...
    ***  MODIFIED CLASS: PUBLIC FINAL javafx.scene.canvas.GraphicsContext
        +++  NEW METHOD: PUBLIC(+) javafx.scene.text.FontSmoothingType getFontSmoothingType()
        +++  NEW METHOD: PUBLIC(+) double[] getLineDashes()
        +++  NEW METHOD: PUBLIC(+) double getLineDashOffset()
        +++  NEW METHOD: PUBLIC(+) void setFontSmoothingType(javafx.scene.text.FontSmoothingType)
        +++  NEW METHOD: PUBLIC(+) void setLineDashes(double[])
        +++  NEW METHOD: PUBLIC(+) void setLineDashOffset(double)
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
    ***! MODIFIED CLASS: PUBLIC ABSTRACT javafx.scene.control.ButtonBase
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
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
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.Slider
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ...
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
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.TabPane
        +++  NEW CONSTRUCTOR: PUBLIC(+) TabPane(javafx.scene.control.Tab[])
        +++  NEW METHOD: PUBLIC(+) javafx.scene.Node lookup(java.lang.String)
    ***! MODIFIED CLASS: PUBLIC ABSTRACT javafx.scene.control.TextInputControl
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.control.TextFormatter getTextFormatter()
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void undo()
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
    ***! MODIFIED CLASS: PUBLIC javafx.scene.control.TreeView
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***  MODIFIED CLASS: PUBLIC javafx.scene.input.PickResult
        +++  NEW CONSTRUCTOR: PUBLIC(+) PickResult(javafx.scene.Node, javafx.geometry.Point3D, double, int, javafx.geometry.Point3D, javafx.geometry.Point2D)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.geometry.Point3D getIntersectedNormal()
    ***! MODIFIED CLASS: PUBLIC javafx.scene.layout.Region
        +++  NEW METHOD: PUBLIC(+) java.lang.String getUserAgentStylesheet()
    ***! MODIFIED CLASS: PUBLIC ABSTRACT javafx.scene.Node
        +++  NEW METHOD: PUBLIC(+) void executeAccessibleAction(javafx.scene.AccessibleAction, java.lang.Object[])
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
    ***! MODIFIED CLASS: PUBLIC ABSTRACT javafx.scene.Parent
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.Scene
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.collections.ObservableMap getProperties()
        +++  NEW METHOD: PUBLIC(+) java.lang.Object getUserData()
        +++  NEW METHOD: PUBLIC(+) void setUserData(java.lang.Object)
    ***! MODIFIED CLASS: PUBLIC javafx.scene.shape.TriangleMesh
        +++  NEW CONSTRUCTOR: PUBLIC(+) TriangleMesh(javafx.scene.shape.VertexFormat)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) int getNormalElementSize()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.collections.ObservableFloatArray getNormals()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.scene.shape.VertexFormat getVertexFormat()
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) void setVertexFormat(javafx.scene.shape.VertexFormat)
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.beans.property.ObjectProperty vertexFormatProperty()
    ***! MODIFIED CLASS: PUBLIC javafx.scene.text.Text
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***! MODIFIED CLASS: PUBLIC javafx.scene.text.TextFlow
        +++  NEW METHOD: PUBLIC(+) java.lang.Object queryAccessibleAttribute(javafx.scene.AccessibleAttribute, java.lang.Object[])
    ***  MODIFIED CLASS: PUBLIC javafx.stage.Window
        +++  NEW METHOD: PUBLIC(+) STATIC(+) FINAL(+) javafx.collections.ObservableMap getProperties()
        +++  NEW METHOD: PUBLIC(+) java.lang.Object getUserData()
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
