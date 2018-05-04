### List vs LinkedList

https://stackoverflow.com/questions/169973/when-should-i-use-a-list-vs-a-linkedlist

* There is one benefit to LinkedList over List (this is .net specific): since the List is backed by an internal array, it is allocated in one contiguous block. If that allocated block exceeds 85000 bytes in size, it will be allocated on the Large Object Heap, a non-compactable generation. Depending on the size, this can lead to heap fragmentation, a mild form of memory leak;

### DataStructures: Array, List, LinkedList, HashSet

### Array
* Find - O(n) operation;
* Sort:
     * insertion sort - partition size is fewer than 16 elements - О(n2);
     * Heapsort - number of partitions exceeds 2 * LogN, where N is the range of the input array - O(n log n);
     * Otherwise - Quicksort algorithm - in the worst case O(n log n).

