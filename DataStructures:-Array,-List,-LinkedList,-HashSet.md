### DataStructures: Array, List, LinkedList, HashSet

### Array
* Find - O(n) operation;
* Sort - 
     * If the partition size is fewer than 16 elements, it uses aninsertion sort algorithm.
     * If the number of partitions exceeds 2 * LogN, where N is the range of the input array, it uses a Heapsort algorithm.
     * Otherwise, it uses a Quicksort algorithm.