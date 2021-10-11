1. Sorting
* Common activity.
* Several sorting algorithms.
* > selection sort
* > Insertion sort
* > bubble sort 
* > merge sort
***
2. Selection sort
* Order list by repeatedly putting smallest value into its final position.
* In place sort.
* => Done without creating a new list, done within given list.
***
3. Code
* Step: write code for simplest case, find smallest and swap.
> public static void selectionSort(int[] array) {
>
> for( int i = 0; i < array.length-1; i++) {
>
> int smallest = array[i];
>
> int smallest = i;
>
> for( int j = i + i; j < array.length; j++) {
>
> if( array[j] < smallest) {
>
> smallest = array[j];
>
> smallestIndex = j;
>
> if(smallestIndex != j){
>
> array[smallestIndex] = array[j];
>
> array[i] = smallest;
>
> }
>
> }