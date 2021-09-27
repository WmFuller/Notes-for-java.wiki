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
> String[] animalNames = {"Baloo", "Flash", "Sid", "Brutus"}; <= Strings implement comparable
>
> for(String name: animalNames) {
>
> System.out.println(name);
>
> }
>
> Arrays.sort(animalNames); <= uses compareTo on String class.
>
> for(String name: animalNames) {
>
> system.out.println(name);
>
> }
>
> Displays: [Baloo, Flash, Sid, Brutus] => 1st for loop
>
> Displays: [Baloo, Brutus, Flash, Sid] => 2nd for loop
*
*
* Example 2: String in an ArrayList
> ArrayList<String> courseList =  new ArrayList<>();
>
> courseList.add("Physics");
>
> courseList.add("Math");
>
> courseList.add("English");
>
> courseList.add("ComputerScience");
>
> System.out.println("Before sort " + courseList);
>
> Collections.sort(courseList);
>
> System.out.println("After sort " + courseList);
>
> Displays: [Physics, Math, English, ComputerScience] => before sort
>
> Displays: [ComputerScience, English, Math, Physics] => after sort
*
*
* Example 3: ArrayList of animal objects
> ArrayList<Animal> zooAnimals = new ArrayList<>();
>
> zooAnimals.add(new Hippo());
>
> zooAnimals.add(new Tiger());
>
> zooAnimals.add(new Lion());
>
> Collections.sort(zooAnimals); => [Error, because Animal does not implement comparable, does not know how to compare 2 animals since no compareTo]
>
> public class Animal implements Comparable <Animal> {
> 
> public int compareTo(Animal otherAnimal) {
>
> private double weight;
>
> if (this.weight < otherAnimal.weight) {
>
> return -1;
>
> }
>
> else if (this.weight > otherAnimal.weight) { 
>
> return 1;
>
> }
>
> else {
>
> return 0;
>
> }
***
7.
> String str1 = "Hello";
>
> String str2 = "Goodbye";
>
> str1.compareTo(str2);
***
8. For assignment 4
* We move the sortingYard array from main into the Railroad class where it is hidden.
* Must be defined as private => proper encapsulation.
* Railroad must provide methods to access sortingYard.
* printTrainReport:
* => Move trains in sortingYard into an arrayList.
* => Sort the ArrayList of trains. Sending to collections.sort which uses compareTo on Train class.
* => 