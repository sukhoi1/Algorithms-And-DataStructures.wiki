### 8 facts on C#
https://habr.com/post/178763/

> System.Array **abstract class** is derived from System.Object => arrays are always reference types, allocated on managed heap.

* CLR team didn't want System.Array to implement IEnumarable<<T>>, ICollection<<T>> and IList<<T>> because of issues to multi-dim arrays. CLR performs a little trick when single-dim, zero-lower bound array type is created, CLR automatically makes array implement IEnumarable<<T>>, ICollection<<T>> and IList<<T>> for T and all base types as long as they are reference types;
* abstract class Array;
* Array type name: System.Object[].

### List vs LinkedList (Add-Remove and Memory, Interface)

https://stackoverflow.com/questions/169973/when-should-i-use-a-list-vs-a-linkedlist

### 
* **Implements IList**;
* **Is backed by array**: List<T> is backed by an array (provides a very compact representation in memory);

### LinkedList<T> (better to say Linked Collection as ICollection, but not IList)
* **Is not even IList<T>** (LinkedList<T> is more cumbersome to use);
* **No index**: There is no real concept of index in a linked list;
* **Memory** There is one benefit to LinkedList over List (this is .net specific): since the List is backed by an internal array, it is allocated in one contiguous block. If that allocated block exceeds 85000 bytes in size, it will be allocated on the Large Object Heap, a non-compactable generation. Depending on the size, this can lead to heap fragmentation, a mild form of memory leak;
* **Most efficient for sequential data**: deleting the first entry, a linked list will nearly always be significantly faster, as there is no searching or moving/copying to do. A List would require moving everything up a spot to accommodate the new item, making prepending an O(N) operation;

### Array vs List vs LinkedList
![](https://i.stack.imgur.com/iBz6V.png)

### DataStructures: Array, List, LinkedList, HashSet

### Array
* Find - O(n) operation;
* Sort:
     * insertion sort - partition size is fewer than 16 elements - О(n2);
     * Heapsort - number of partitions exceeds 2 * LogN, where N is the range of the input array - O(n log n);
     * Otherwise - Quicksort algorithm - in the worst case O(n log n).

### Example: Collection vs Array on Value Type
```
struct Point
{
   public int x;
   public int y;
}

static void Main(string[] args)
{
    var p = new Point();  p.x = 5; p.y = 9;
    var list = new List<Point>(10);
    list.Add(p);
    list[0].x = 90; // compilation error

    var array = new Point[10];
    array[0] = p;
    array[0].x = 90; // good
}
```