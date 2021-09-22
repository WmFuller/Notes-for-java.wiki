1. Classes vs. Objects
* Classes are used to create objects, main is the first thing created in a new java file and is where all other classes are called to and the object within the main class are created.
* Classes are the base template for objects. Private data fields and getters and setters can used inside of classes that are then used in the objects that are being created.
* Objects have states and behaviors, i.e. A dog has states such as color, size, and name, and behaviors such as tail wagging, barking and eating.
***
2. Constructors
* All classes in java have constructors, if you do not specify a constructor java will create one for you.
* Constructors are used to give the initial values to objects that are being created. 
* Constructors are also used to give the objects shape.
* Constructors do not have a return type.
***
3. Instance Variables
* Instance variables are declared within a class but outside of a method.
* Instance variables are created when a new object is created.
* Example: Dog myDog = new Dog();// The new keyword creates and instance variable of the object Dog.
* Instance variables are visible to all classes.
***
4. Encapsulation
* Encapsulation is used to hide variables within methods.
* Setters and Getters are used to to get the value of the each variable.
* Private variables are used in the class to prevent direct modification of the values.
* Getters and Setters are used to modify and see each the values of the variables.
***
5. Object Reference Variables
* When a new object is created, i.e. Dog myDog = new Dog();, myDog is a reference variable that is used to call to that specific Dog object.
***
6. Inheritance
* Superclasses and subclasses.
* A superclass is used as a template for multiple types of objects that share several characteristics but are all different.
* i.e. class Dog that contains base characteristics of all dogs such as size, color, and name. 
* Subclasses use the extends keyword to get characteristics from the superclass, but each subclass has its own name and size and color that it uses the @Override keyword to override the base name in the superclass.
* The super keyword is used to directly call to the parent (superclass), this is because when a instance of the subclass is created an instance of the superclass is also created, and the super keyword is used to give data to the superclass from the subclass.
***
7. Overriding methods 
* Uses the keyword @Override.
* Is used in inheritance where the superclass has a set characteristic of an object that a subclass must then override with it's own.
* Ex => In assignment 2 we had the actor class which had a baseline motto, and then each of the different types of actors had to override that baseline motto with their own motto.
***
8. Polymorphism
* Polymorphism refers to the ability in java to refer to any child object of a superclass.
* When you use the superclass to refer to the subclass.
***
9. Dynamic Binding
* Dynamic binding refers to when overriding is occurring between superclasses and subclasses.
***
10. Arrays
*
***
11. Abstract Classes
* Abstract classes are used as a superclass that cannot create any specific instances.
* When the superclass is so abstract that it is not directly describing anything the class should be made abstract.
***
12. Abstract methods
* HAve no internal code, subclasses must override for it to be of any use.
* public abstract eat(); <= that's all the abstract method is, allows the subclass to do all the work.
***
13. Interfaces
* Acts similar to abstract classes, but only contains abstract methods.
* Have no constructors
* Has only constants
* Subclass overrides the methods within the implemented interface.
***
14. ArrayList
* Acts similar to an array, but has no size constraints 
* only stores objects
* .size, .get, .remove, .add are used to read size, contents, remove an object, and add an object 