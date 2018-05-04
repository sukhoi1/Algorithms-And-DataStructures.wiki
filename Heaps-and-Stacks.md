* Proccess - Heap;
* Thread - Stack;
* High Frequency Heap is used to store commonly used internal data structures such as the method table of types;
* Large Object Heap - A garbage collection doesn't just get rid of unreferenced objects, it also compacts the heap. That's a very important optimization. It doesn't just make memory usage more efficient (no unused holes), it makes the CPU cache much more efficient;
* a table of synchronisation blocks - sync block index is an index into a table of synchronisation blocks, each object can have a sync block, Monitor.Enter and Monitor.Exit;