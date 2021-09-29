1. Notes 
* API: Application programmer interface
* Static Data Structure
* => Data structure that has a fixed size and cannot grow or shrink if needed (Array).
* Dynamic Data Structure 
* => Data structure that grows and shrinks during execution time (Linked List).
***
2. Stacks <= Assignment 5
* Linear data structure.
* Last in, First out (LIFO).
* Insertions and deletions are made only at the top.
***
3. Queues <= Assignment 7
* Linear data structure.
* First in, First out (FIFO).
* Deletions are made only at the front (head).
* Insertions are made only at the end (tail).
* Represents a waiting line.
***
4. Vector and stack
* Were supported before the java collections framework was introduced in 1998.
* Java 2 was when the collections were added.
* => Vector and stack were redesigned to fit into collections.
* => Needed to support backwards compatibility.
* Vector
* => After Java 2, is the same as an ArrayList, except for synchronized accessing and modifying methods, only used in multithread programming.
* => If you don't need synchronized methods use the ArrayList.
* => Used with more than one thread.
***
5. Stacks
* Extends vector and this causes a few issues if not used properly.
* Insertions and deletions must be made only on the top of the stack. // important
* Stack operations (JCF)
* => push: add a new element to top of stack.
* => pop: Remove element on top of stack.
* => peek: examining element on top of stack without removing.
* => empty (isEmpty now): returns true if stack is empty. 
***
6. What is a stack
* Conceptually: Like plates in a buffet, top one is first to be removed (Last in, First out).
* Operations: push, pop, peek, empty(isEmpty).
***
7.
* how to get size a stack
> simpleStack.size();
* Do not use that inside a for loop because when you pop something off the stack the size of the stack gets smaller.
* Use a while loop.
> While(!simpleStack.empty) { <= If something returns true or false exclamation point before call will work until.
***
8. Assignment 5
* Part 1: Use stack class in JCF
* => Please only use push, pop, peek, empty, size;
* Part 2: Creation of a generic stack.
* => You will use an ArrayList to store data.
* => You will write the methods push, pop, peek, isEmpty, size.
* In main class
* => Place generic methods
* => sort
* => displayNumberOfOccurances
* => printStack
* Two files
* => Integers
* => Strings
***
9. Problem: Move values in an array and place on a stack.
> public static void main(){
>
> // create an integer stack, using a class not JCF
>
> stackOfIntegers myStack = new stackOfIntegers();
> // Move these values onto stack
>
> int[] values = {2, 4, 6, 8, 10};
> 
> for(int i = 0; i < values.length; i++) {
>
> myStack.push(values[i]);
>
> }
>
>
> while(!myStack.isEmpty()) { 
>
> System.out.println(myStack.pop);
>
>
>
> class stackOfIntegers {
>
> private ArrayList<Integer> list;
>
> public stackOfIntegers {
>
> list = new ArrayList<>();
>
> }
>
> public int getSize() {
>
> return list.size();
>
> }
>
> public Integer pop() {
>
> return list.remove(getSize()-1);
>
> }
>
> public void push(Integer value) {
>
> list.add(Value);
>
> }
>
>
> public boolean isEmpty() {
>
> return list.isEmpty();
>
> }