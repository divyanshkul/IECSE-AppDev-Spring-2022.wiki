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

# Dart and OOP

Dart is an object-oriented programming language, and it supports all the concepts of object-oriented programming such as classes, object, inheritance, mixin, and abstract classes. As the name suggests, it focuses on the object and objects are the real-life entities. The Object-oriented programming approach is used to implement the concept like polymorphism, data-hiding, etc.

## Class
We use `class` keyword to create a class in Dart. Instance Variables and Instance Methods live on the object. `this` keyword inside an instance method points to the object itself, hence we can access a property of the object.
A Class is a user-defined data type that describes the characteristics and behavior of it. To get all properties of the class, we must create an object of that class. The syntax of the class is given below.

```dart
class ClassName {  
    <fields>  
    <getter/setter>     
    <constructor>  
    <functions>  
}
```
### A class with a constructor
A constructor is an instance method that is invoked when an object is created from the class. This is a good place to initialize instance variables. A constructor function has the same name as the class.
```dart
// simple Persona class with constructor
class Person {
  
  // instance variables with `null` value
  String firstName, lastName;
  
  // instance variable with `null` value
  int age;

  // constructor function
  Person( String firstName, String lastName, [ int age = 18 ] ) {
    this.firstName = firstName;
    this.lastName = lastName;
    this.age = age;
  }

  // instance methods
  String getFullName() {
    return this.firstName + " " + this.lastName; // `this` points to the object itself
  }
}

```
Usage in main()
```dart
/**
 * A constructor function of the class is implicitly called by the Dart when an object is created from it.
 * The default constructor method has the same name as the class.
 * 
 * A constructor function is generally used to initialize instance variables,
 * with values passed by the user while creating an object. 
 */
void main() {

  // create `ross` object
  Person ross = new Person( 'Ross', 'Geller' );
  print( "Full name: ${ ross.getFullName() }" );
  print( "Age: ${ ross.age }" );
}


```


## Object
An object is a real-life entity such as a table, human, car, etc. The object has two characteristics - state and behavior. Let's take an example of a car which has a name, model name, price and behavior moving, stopping, etc. The object-oriented programming offers to identify the state and behavior of the object.

We can access the class properties by creating an object of that class. In Dart, The object can be created by using a new keyword followed by class name. The syntax is given below.

```dart
var objectName = new ClassName(<constructor_arguments>)  
```
## Inheritance
Dart supports inheritance, which is used to create new classes from an existing class. The class that to be extended is called parent /superclass, and the newly created class is called child/subclass. Dart provides extends keyword to inherit the properties of parent class in child class. The syntax is given below.

```dart
class child_class_name extends parent_class_name
```








