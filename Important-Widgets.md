# Material App 
Material App the main or core component of flutter. It contains widgets that are used for the material design of an application. We can access all the other components and widgets provided by Flutter SDK. Text widget, Dropdownbutton widget, AppBar widget, Scaffold widget, ListView widget, StatelessWidget, StatefulWidget, IconButton widget, TextField widget, Padding widget, ThemeData widget, etc. are the widgets that can be accessed using MaterialApp class.

The following code shows a simple code snippet which calls MaterialApp():

```void main() {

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
The scaffold is class used in flutter for application design. It implements the basic material design visual layout structure. This class provides API for showing snackBar, drawers, bottom sheets.Scaffold will expand or occupy the whole device screen. It will occupy the available space. Scaffold will provide a framework to implement the basic material design layout of the application. 
## Properties of Scaffold:
1) AppBar: It displays a horizontal bar which mainly placed at the top of the Scaffold. appBar uses the widget AppBar which has its own properties like elevation, title, brightness, etc. 
2) Body: It will display the main or primary content in the Scaffold. It is below the appBar and under the floatingActionButton. The widgets inside the body are at the left-corner by default. 

The following code shows a simple code snippet which calls Scaffold():

```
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







