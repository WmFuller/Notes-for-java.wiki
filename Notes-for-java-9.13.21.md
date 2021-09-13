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