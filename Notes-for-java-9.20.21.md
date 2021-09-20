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
>    //add, size, get; are defined in terms of E
>
> }
*
* E is a place holder for the type of elements in the ArrayList.
