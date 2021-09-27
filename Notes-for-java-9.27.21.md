1. Chapter 20 Liang Collections
* Data Structures => Used to store collections of data in many different ways.
* => Contain operations for accessing and manipulating elements.
* 
* What we want to learn:
* => Efficiency of data structures.
* => How and when to use different data structures.
***
2. Collections
* Container object.
* Linear(ArrayList, Stacks, Queues).
* Non-Linear(Trees).
* Java Collection Framework (JCF)
* => Supports 2 types of collections.
*
* => Collection
*    => List: Priority Queue
*    => Stack: Linked Lists
*    => Queue: Sets
*
* => Maps
*    => Store Key/Value pair
***
3. List Interface
* Extends Collection Interface.
* Storing elements in sequential order.
***
4. List interface methods
* Contains all the methods from the collection interface. ex. add, remove, addAll, removeAll, contains, isEmpty, containsAll, etc.
* Adds additional list specific methods.
* => Position oriented methods.
*     => new iterator(forward and backwards).
***
5. Collection static method 
* Static method
* => Method that is referenced without an instance of the class.
* => Contains the word static.
* Collections contain static methods for many common operations.
* => Sort => Assignment 4
* => binarySearch
* => reverse
***
6. Collection Static Method Examples
* Sort method
* Example 1: Strings in an array
> String[] animalNames = {"Balbo", "Flash", "Sid", "Brutus"};
>
> for(String name: animalNames) {
>
> System.out.println(name);
>
> }
>
> Arrays.sort(animalNames);
>
> for(String name: animalNames) {
>
> system.out.println(name);
>
> }
