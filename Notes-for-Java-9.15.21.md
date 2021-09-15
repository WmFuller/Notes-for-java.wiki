1. Java contains predefined classes
* Scanner
* String
* etc...
***
2. Java contains predefined interfaces
* Comparable interface
* Cloneable
* Iterator
***
3. Comparable Interface
* => Ch.13 Liang
* Used to compare two objects.
* Contains one abstract method. Called the compare to.
* In the java.lang package. Which is automatically imported by default.
* It is called a generic interface.
* ex.
* public interface Comparable<E> {// All is predefined in java
*    public abstract int compareTo(E o); // E is just a data type, o is a variable. int is return type.
* }// called a generic data type, will be replaced with concrete type when implementing interface! 
*
* Definition
* public abstract int compareTo(E o);
* => int is return type
* => (-1, 0, 1)
* => (less than 0, 0 if two objects are equal, greater than 0)
***
4. Any class that implements Comparable
* Now has ability to compare two objects of this type.
* Up to the programmer to decide how to compare two objects.
* Interface provides the flexibility.
***
5. A lot of classes implement Comparable
* String 
* => String str1 = "abc";
* => String str2 = "def";
* => System.out.println("str1.compareTo(str2));
* => Strign class provided the implementation for compare.
***
6. Assignment 4
* Use the predefined comparable interface!
* Do not create your own comparable interface in your code. This will mess things up.
***
7. Cloneable interface
* => Ch.13 Liang
* Indicates that an object can be cloned (exact copy made).
* called a marker Interface.
* => which means it does not contain any abstract methods.
* => Used to indicate that an object can be cloned.
*
* public interface Cloneable {
* }
* => We will use the clone() method in object class.
*
* public class Example {
*    public static void main(...) {
*       int[] numArray = {5, 10, 15, 20, 25};
*       int[] numArryClone = numArray.clone();// Array class implements cloneable Interface
*       // change numArray
*       numArray[0] = 0;
*       // display both arrays
*       // this create two independent array objects.
*    }
* }
***
8. Shallow vs Deep Clone 
* Object class contains clone() method.
* => Creates an exact copy of the object field by field.
*
* Shallow clone
* => Original object and clone are not 100% disjoint independent objects.
* => Data field: exact copies
* => Object reference: only reference of object are copied
*
* Deep clone 
* => Original and clone are 100% disjoint.
* => Data field: Same as shallow
* => Object reference: Complete copy is made
***
9. Iterator interface
* Will cover in a few lectures.
***
10. Class design Guidelines
* Cohesion
* => Class that represents a single entity.
* Encapsulation
* => Hiding data to increase the maintainability of code. [important]
* Inheritance vs Aggregation
* => Create proper relationships
*    => Is-A relationship: inheritance
*    => Has-A relationship: Aggregation (car Has-A engine) <= Assignment 4
* Abstract classes(Strong Is-A relationship) vs Interfaces(Weaker Is-A, also called a role)