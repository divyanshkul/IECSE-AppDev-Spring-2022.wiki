# MaterialApp 
`MaterialApp` is the main or core component of Flutter. It contains widgets that are used for the material design of an application. We can access all the other components and widgets provided by Flutter SDK. `Text` widget, `DropdownButton` widget, `AppBar` widget, `Scaffold` widget, `ListView` widget, `StatelessWidget`, `StatefulWidget`, `IconButton` widget, `TextField` widget, `Padding` widget, `ThemeData` widget, etc. are the widgets that can be accessed using MaterialApp class.

## Some Properties of MaterialApp

* **color**: It controls the primary color used in the application.
* **darkTheme**: It provided theme data for the dark theme for the application.
* **debugShowCheckedModeBanner**: This property takes in a boolean as the object to decide whether to show the debug banner or not.
* **home**: This property takes in widget as the object to show on the default route of the app.
* **theme**: This property takes in `ThemeData` class as the object to describe the theme for the `MaterialApp`.
* **themeMode**:  This property holds `ThemeMode` enum as the object to decide the theme for the `MaterialApp`.
* **title**: The title property takes in a `String` as the object to decide the one-line description of the app for the device.
* **routes**: The routes property takes in `LogicalKeySet` class as the object to control the app’s topmost level routing.
* **navigatorObserver**: This property holds `List<NavigatorObserver>` as the object to create a list of observers for the navigator.


### Code Snippet

```dart 
void main() {

  runApp(MaterialApp(
    title: 'IECSE AppDev Spring BootCamp 2022',
    theme: ThemeData(
      primarySwatch: Colors.green
    ),
    home: Scaffold(
      appBar: AppBar(
        title:Text(
          'IECSE AppDev Spring BootCamp 2022'
        )
      ),
    ),
  ));
}
```
# Scaffold
The `Scaffold` is class used in Flutter for application design. It implements the basic material design visual layout structure. This class provides API for showing snack bars, drawers, bottom sheets. `Scaffold` will expand or occupy the whole device screen. It will occupy the available space. `Scaffold` will provide a framework to implement the basic material design layout of the application. 

## Properties of Scaffold:
* **AppBar**: It displays a horizontal bar which mainly placed at the top of the Scaffold. `appBar` uses the widget `AppBar` which has its own properties like elevation, title, brightness, etc. 
* **Body**: It will display the main or primary content in the `Scaffold`. It is below the `appBar` and under the `floatingActionButton`. The widgets inside the body are at the left-corner by default. 

### Code Snippet

```dart
Widget build(BuildContext context)
{
  return Scaffold(
    appBar: AppBar(
      title: Text('GeeksforGeeks'),
    ),
    body: Center(
      child: Text("Welcome to GeeksforGeeks!!!",
        style: TextStyle(
          color: Colors.black,
          fontSize: 40.0,
        ),
      ),
    ),
}
```
# AppBar
`AppBar` is usually the topmost component of the app (or sometimes the bottom-most), it contains the toolbar and some other common action buttons. As all the components in a flutter application is a widget or a combination of widgets. So `AppBar` is also a built-in class or widget in flutter which gives the functionality of the AppBar out of the box.
## Key Properties of Appbar Widget:
* **actions**: This property takes in a list of widgets as a parameter to be displayed after the title if the `AppBar` is a row.
* **title**: This property usually takes in the main widget as a parameter to be displayed in the AppBar.
* **backgroundColor**: This property is used to add colors to the background of the `Appbar`.
* **elevation**: This property is used to set the z-coordinate at which to place this app bar relative to its parent.
* **shape**: This property is used to give shape to the `Appbar` and manage its shadow.

### Code Snippet

```dart
void main() {
  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(
        title: Text('GeeksforGeeks'),
      ), //AppBar
      body: const Center(
        child: Text(
          'GeeksforGeeks',
          style: TextStyle(fontSize: 24),
        ), //Text
      ), // center
    ), //Scaffold
    debugShowCheckedModeBanner: false, //Removing Debug Banner
  )); //MaterialApp
}
```
# Container

The `Container` in Flutter is a parent widget that can contain multiple child widgets and manage them efficiently through width, height, padding, background colour, etc. It is a widget that combines common painting, positioning, and sizing of the child widgets. It is also a class to store one or more widgets and position them on the screen according to our needs. Generally, it is similar to a box for storing contents. It allows many attributes to the user for decorating its child widgets, such as using margin, which separates the container with other contents.

A container widget is same as ```<div>``` tag in HTML. If this widget does not contain any child widget, it will fill the whole area on the screen automatically. Otherwise, it will wrap the child widget according to the specified height & width.

## Properties of Container Class:

* **child**:  Container widget has a property `child` which stores its children. The child class can be any widget. Let us take an example, taking a text widget as a child. 
* **color**:  The `color` property sets the background color of the entire container. Now we can visualize the position of the container using a background color.
* **height** and **width**: By default, a container class takes the space that is required by the child. We can also specify `height` and `width` to the container based on our requirements.
* **margin**: The `margin` is used to create an empty space around the container. Observe the white space around the container. Here `EdgeInsets.geometry` is used to set the margin. `all()` indicates that margin is present in all four directions equally.
* **padding**: The `Padding` is used to give space from the border of the container from its children. Observe the space between the border and the text.
* **alignment**: The `Alignment` is used to position the child within the container. We can align in different ways: bottom, bottom center, left, right, etc. here the child is aligned to the bottom center.
* **decoration**: The decoration property is used to decorate the box(e.g. give a border). This paints behind the child. Whereas `foregroundDecoration` paints in front of a child. Let us give a border to the container. But, both color and border color cannot be given.

### Code Snippet

```dart
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: Text("Container example"),
        ),
        body: Container(
          height: 200,
          width: double.infinity,
          color: Colors.purple,
          alignment: Alignment.center,
          margin: EdgeInsets.all(20),
          padding: EdgeInsets.all(30),
          decoration: BoxDecoration(
            border: Border.all(color: Colors.black, width: 3),
          ),
          child: Text("Hello! i am inside a container!",
              style: TextStyle(fontSize: 20)),
        ),
      ),
    );
  }
}
```
# Column
`Column` Widget allows a user to arrange its contents vertically.

To cause a child to expand to fill the available vertical space, wrap the child in an `Expanded` widget.
```dart
Widget tile(...) {
    ...
    return Column(
        mainAxisAlignment: ...
        mainAxisSize: ...
        crossAxisAlignment: ...
        children: [
            ...
        ],
    );
}
```

# Row
As we see `Column` distributes content vertically, `Row` is used for horizontal distribution of contents. `Row` widget displays its children in a horizontal array.

To cause a child to expand to fill the available horizontal space, wrap the child in an `Expanded` widget.
```dart
Widget tile(...) {
    ...
    return Row(
        mainAxisAlignment: ...
        mainAxisSize: ...
        crossAxisAlignment: ...
        children: [
            ...
        ],
    );
}
```

### Useful links

[Flutter Widgets Catelog](https://flutter.dev/docs/development/ui/widgets)

[Container cheat sheet](https://medium.com/jlouage/container-de5b0d3ad184)

[Row/Column cheat sheet](https://medium.com/jlouage/flutter-row-column-cheat-sheet-78c38d242041)






