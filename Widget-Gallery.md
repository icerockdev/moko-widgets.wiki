# InputWidget
## SystemInputViewFactory
code:
```kotlin
val theme = Theme {
    factory[InputWidget.DefaultCategory] = SystemInputViewFactory(
        background = Background(
            fill = null, // Fill
            border = null, // Border
            shape = null // Shape
        ),
        margins = null, // MarginValues
        padding = null, // PaddingValues
        textStyle = TextStyle(
            size = null, // Int
            color = null, // Color
            fontStyle = null // FontStyle
        ),
        labelTextColor = null, // Color
        textHorizontalAlignment = null, // TextHorizontalAlignment
        textVerticalAlignment = null, // TextVerticalAlignment
        iosFieldBorderStyle = null // IOSFieldBorderStyle
    )
}

val input = with(theme) {
    input(
        size = WidgetSize.WidthAsParentHeightWrapContent,
        id = Id.NickNameInput,
        label = const("Никнейм*"),
        field = viewModel.nicknameField,
        enabled = null, // LiveData<Boolean>
        inputType = null, // InputType
        maxLines = null // LiveData<Int?>
    )
}
```
preview:

| Android  | iOS |
| ------------- | ------------- |
| Content Cell  | Content Cell  |

## FloatingLabelInputViewFactory
code:
```kotlin
val theme = Theme {
  
}

val input = with(theme) {
  input(
  )
}
```
preview:

| Android  | iOS |
| ------------- | ------------- |
| Content Cell  | Content Cell  |