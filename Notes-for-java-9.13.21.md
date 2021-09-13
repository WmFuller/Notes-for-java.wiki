1. Interfaces
* Contains 100% abstract methods.
* Java does not support multiple inheritance.
* Multiple inheritance leads to the diamond of death where a method is child to two other methods and the inheritance is broken.
* Java supports multiple conformance to an interface.

***

2. Defining an interface
* interface interfaceName {
*    abstract methods;
* }
*
* interface Pet {
*    public abstract void beFriendly(); // not necessary 
*    public abstract void play();
* }
*
* Pet somePet = new Pet(); <= Error, Cannot create instance of Pet.
* Pet[] myPets = new Pet[5]; <= No pet objects were created, Only allocated memory for an array the will hold Pet references.

***

3. Using an interface
* class Dog implements Pet { <= Note: "implements" is used with interfaces.
*     @override
*     Public void beFriendly() {
*        System.out.println("Wag tail");
*     }
*
*     @override
*     public void play() {
*        System.out.println(".....");
*     }
* }//Dog
*
* extends => when creating a subclass (child) of a regular class or abstract class.
* implements => when creating a child of an interface.
*
* class Bulldog extends Dog implements Pet {
* }
*
* Everything else is the same, Pet is a superclass and can serve as a datatype.

***

4. Interfaces vs Abstract classes
* Interfaces
* - Constructors: None.
* - Variables: Only constants.
* - Methods: Abstract only.
*
* Abstract classes
* - Constructors: invoked by subclass.
* - Variables: can have any type of variable.
* - Methods: abstract and concrete.

***

5. Example. Abstract class and Interface
* abstract class Animal { 
*    private String name; // Still has instance variables
*    private double weight;
*
*    public Animal() { // Still can have constructors
*        // 1st line of code is a call to super
*    }
*
*    public abstract eat(); // abstract method forces subclasses to provide implementation.
* }
*
* interface Pet {
*    public abstract void beFriendly();
*    public abstract void play();
* }
*
* abstract class Canine extends Animal {
*    // add any canine methods
* }
*
* class Bulldog extends Canine implements Pet { // Bulldog is the concrete class.
*    @override
*    public void beFriendly() {
*       System.out.println("Wag tail");
*    }
*
*    @override <= Java creates default constructor since one is not included with 1st line a call to super
*    public void play() {
*       // code to play
*    }
*
*    @override
*    public void eat() {
*       System.out.println("Bulldog is eating");
*    }
* }// Bulldog
*
* [Object <= Animal <= Canine <= Bulldog]
* Bulldog Is-A Canine
* Bulldog Is-A Animal
* Bulldog Is-A Pet 
* All of this results in many Is-A relationships.