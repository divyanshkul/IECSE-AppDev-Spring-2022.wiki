# Concepts of OOP
Object-oriented programming combines a group of data attributes with functions or methods into a unit called an "object." Typically, OOP languages are class-based, which means that a class defines the data attributes and functions as a blueprint for creating objects, which are instances of the class.

A simple example would be a class representing a person. The person class would contain attributes to represent information such as the person’s age, name, height, etc. The class definition might also contain functions such as "sayMyName" which would simply print that person’s name to the screen.
```dart
class Person{

// attributes
int age;
String name;
double height;

// constructor
Person(String name){
this.name = name;
 }

// method or fucntion
void sayMyName(){
print("My name is $name");
 }
}
```
A family could be constructed by instantiating person objects from the class for each member of the family. Each person object would contain different data attributes since each person is unique.

```dart
void main(){
 Person p1 = Person("Praveen");
 p1.sayMyName();
 // prints `My name is Praveen`
}
```


This programming style is pervasive in popular programming languages such as Java, C++, Python, JavaScript and C# among others. By defining sets of classes that represent and encapsulate objects in a program, the classes can be organized into modules, improving the structure and organization of software programs.