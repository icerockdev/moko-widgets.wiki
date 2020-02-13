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
| ![image](https://user-images.githubusercontent.com/5010169/74401459-e20d5c80-4e53-11ea-9d97-6f13d80abd88.png) | ![Simulator Screen Shot - iPhone 11 - 2020-02-13 at 11 32 48](https://user-images.githubusercontent.com/5010169/74401698-aa52e480-4e54-11ea-8b47-618056957514.png)  |
| ![Screenshot_1581568231](https://user-images.githubusercontent.com/5010169/74401592-5516d300-4e54-11ea-9383-52a436fbf584.png) | ![Simulator Screen Shot - iPhone 11 - 2020-02-13 at 11 32 58](https://user-images.githubusercontent.com/5010169/74401739-c6568600-4e54-11ea-9557-e9272ab6c699.png)  |

## FloatingLabelInputViewFactory
code:
```kotlin
val theme = Theme {
    factory[InputWidget.DefaultCategory] = FloatingLabelInputViewFactory(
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
        labelTextStyle = TextStyle(
            size = null, // Int
            color = null, // Color
            fontStyle = null // FontStyle
        ),
        errorTextStyle = TextStyle(
            size = null, // Int
            color = null, // Color
            fontStyle = null // FontStyle
        ),
        textHorizontalAlignment = null, // TextHorizontalAlignment
        underLineColor = null, // Color
        underLineFocusedColor = null // Color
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
| ![Screenshot_1581567975](https://user-images.githubusercontent.com/5010169/74401493-fa7d7700-4e53-11ea-9343-0835e8306c3f.png) | ![Simulator Screen Shot - iPhone 11 - 2020-02-13 at 11 32 48](https://user-images.githubusercontent.com/5010169/74401707-b2ab1f80-4e54-11ea-8cb6-f277eabc31bb.png)  |
| ![Screenshot_1581568231](https://user-images.githubusercontent.com/5010169/74401595-5cd67780-4e54-11ea-86b5-7cecf3ff9af7.png) | ![Simulator Screen Shot - iPhone 11 - 2020-02-13 at 11 32 58](https://user-images.githubusercontent.com/5010169/74401752-cce4fd80-4e54-11ea-9566-0224df01ed9c.png)  |

## FlatInputViewFactory
code:
```kotlin
val theme = Theme {
    factory[InputWidget.DefaultCategory] = FlatInputViewFactory(
        backgroundColor = null, // Color
        margins = null, // MarginValues
        textStyle = TextStyle(
            size = null, // Int
            color = null, // Color
            fontStyle = null // FontStyle
        )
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
| ![Screenshot_1581567975](https://user-images.githubusercontent.com/5010169/74401534-213bad80-4e54-11ea-85b8-5035efcb33b4.png) | ![Simulator Screen Shot - iPhone 11 - 2020-02-13 at 11 32 48](https://user-images.githubusercontent.com/5010169/74401723-ba6ac400-4e54-11ea-97ff-8e84ee985158.png)  |
| ![Screenshot_1581568231](https://user-images.githubusercontent.com/5010169/74401603-665fdf80-4e54-11ea-912e-1f1433c2816e.png) | ![Simulator Screen Shot - iPhone 11 - 2020-02-13 at 11 32 58](https://user-images.githubusercontent.com/5010169/74401765-d53d3880-4e54-11ea-8087-16dfc94fdcf8.png)  |