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