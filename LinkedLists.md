Adv:
1.Linked lists are dynamic dsc(arrays are not).
2.it can allocate the needed memory in run time.
3. very efficient if we want to manipulate the first elements.
4. Easy implementation
5. Can store items with different sizes: an array assumes every element to be exactly same.
6. it easier for linked list to grow organically. An array's size needs to be known ahead of time, or re created when it needs to grow.

Disadvantages:
1. Waste of memory because of references
2. Nodes in a linked list must be read in order from the beginning as linked lists have a sequential access(array items can be reached via indexes in O(1) time
3. Difficulties arise in linked lists when it comes to reverse traversing. Singly linked lists are extremely diff to navigate backwards.
4: soln doubly linked list but wastage of memory allocating space for back pointer.

Time COmplexity:
Insert/remove
element @start = O(1)
element @end = O(N)
