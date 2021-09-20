1. Wrappers: Primitive data types
* Primitive data types are NOT objects.
* int, double, char, boolean.
***
2. Primitive Wrappers
* Wrapper class for all primitives.
* Wrapper class in most cases have same name as primitive.
* Byte, Double, Short, Boolean, Integer, Character.
***
3. Java does automatic conversions
* Primitive => Wrapper [Boxing]
* Wrapper => Primitive [Unboxing]
***
4. What is a generic
* A class or method with generic types that the compiler will replace with concrete types.
* Generis types are also called a parameterized type.
* The class or method is designed so that it stores, operates on, and manages objects whose type is not specified until that class is instantiated.
* Example: ArrayList is a generic type.
* Can create an ArrayList of any type <= key point
* Generic type E will be replaced with concrete types.
*
> public class ArrayList<E>// Replace E with concrete type when instantiated the arraylist.
> {
>
>    //Arraylist methods
>
>    //add, size, get; are defined in terms of E
>
> }
*
* E is a place holder for the type of elements in the ArrayList.
* Comparable interface is a generic interface.
* Can compare objects of any type.
***
5. Note
* It is customary to use short uppercase letters for type parameters.
* E => element type in a collection.
* T => general type.
*
* To use a generic class, you must instantiate parameter type.
> ArrayList<Dog> myDogs = new ArrayList<>();
* <Dog> indicating to replace E with Dog.
***
6. ArrayList
* Like an array => can be indexed, etc...
* Unlike an array => do not need to specify the size.
* Is a generic class.
> ArrayList<int> numbers = new ArrayList<>();// cannot use int
>
> ArrayList<Integer> numbers = new ArrayList<>(); // Must use the key word integer
>
>    numbers.add(10);
>
>    numbers.add(20);
>
>    System.out.println(numbers.size());// Displays: 3
>
>    System.out.println(numbers);// Displays: [10, 20]
>
>    nmbers.remove(1);
>
>    Sysytem.out.println(numbers);// displays: [10]
***
7. ArrayList with objects
> ArrayList<Animal> zoo = new ArrayList<>();
>
> Hippo myHippo = new Hippo();
>
> zoo.add(myHippo);
>
> zoo.add(new hippo());// can do this, creates the new object and automatically puts it into the ArrayList
* Hippo Is-A Animal
* Can still do something like this
> for(int i = 0; i < zoo.size; i++) {// .length is an attribute for regular array, and .length is a method on strings.
* 
* What is:
* zoo => ArrayList [Animal reference (address)]
* zoo.get(i) => Animal address to a specific animal on the heap (hippo, lion, ...)
* zoo.get(i).getName(); => String, zoo.get(i) is the animal itself, .getName is a method that returns a String, dynamic binging will occur when this method is called.
* zoo.get(i).getName(); can be renamed as
* Animal aAnimal = zoo.get(i);
* String aName = aAnimal.getName();
***
8. Defining Generic Classes, Interfaces, and Methods
* Can define my own generic classes, interfaces, and methods.
* Must place the generic type after class name or interface name.
* Doing classes first:
> public class ArrayList<E>
>
> public clas GenericStack<E> {// <E> states that it is generic
>
> }
* A class can have multiple parameter types
> public class GenericStack<E1,E2,E3> {
>
> }
*
* Example
> class GenericExample<E,T> {
>
> private ArrayList<E> list1 = new ArrayList<>();// cannot define an ArrayList with multiple types
>
> private ArryaList<T> list2 = new ArrayList<>();
>
> public void someMethod(E value1, T value2) {// Two parameters, when class is instantiated whatever E is, list1 will store that, same for T.
>
> list1.add(value1);// can do this since the dat types match
>
> list2.add(value2);
>
> }
***
9. Generic methods
* Place the generic type before the return type.
* Method in say assignment #5
> public static <E> void printList(E[] list) {// <E> defines method to be generic, void is return type, E[] is a generic list.
>
> E is indicating that this method accepts a generic type. If E is left off then E[] cannot be resolved. The compiler will think E is a data type.
>
> }
*
> public static <E, T> void printList(E value1, E value2, T value3) {
>
> <E, T> says this method accepts multiple generic types specifically E and T
>
> }
***
10. Unbounded generic <E>
> public static <E> void printList(E[] list){
>
> }
*
> public static <E extends object> void printList(E[] list) {// unbounded generic 
>
> }
***
11. Bounded generic
> public static <E extends Animal> void printList(E[] list) {
>
> }
* Means:
* E is a subclass of Animal, E is restricted.
* E[] must be invoked with an array of Animals
* Note:
* The extends keyword when applied to parameter types means extends or implements.
*
> public static <E extends Comparable<E>> void printList(E[] list) {
>
> }
* Says that we must send in an array whose elements are comparable, (E is restricted to objects that implement comparable)