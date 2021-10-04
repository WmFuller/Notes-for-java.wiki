1. Queues and priority queues
* Represent a waiting line, insert at end, delete at front, First in first out (FIFO).
* Priority queues, elements are assigned a priority, priority comes into play when removing elements.
* Element with highest priority comes out of pqueue first.
* use comparable to determine highest priority.
***
2. Queues operations
* offer
* => Insert a new element into end of queue (also used with priority queues).
* => add method from collection interface still works, bad practice to use, good practice is to use offer.
* remove
* => removes the element at the front of queue (in priority queue, removes element with the highest priority)
* => throws an exception if attempt to remove from empty queue.
***
3. pQueue priority
* priorityQueue <Integer implements Comparable> pQueue = new PriorityQueue<>();
* With numbers the highest priority is the smallest value.
* 