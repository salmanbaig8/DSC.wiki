1.) Search

* Search operation yields same result
* ArrayList operation is pretty fast compared to Linkedlist search
* Can use random access using arrays: getItem(int index) : O(1) 
* Linkedlist performance is O(N) time complexity
* ArrayList maintains index based system for its elements as it uses arrays as DSC, which implicitly makes it faster for searching an element in list.
* Linkedlist requires traversal of all items for searching an element

2) Deletion
* LinkedList remove operation takes O(1) time if we remove items from the beginning.
* Arraylist 1st element takes O(N) , last element O(1), but it requires reconstruction.
* So Linkedlist is better for that operation
* Reason: Linkedlist basically operates with pointers; removal only requires change in the pointer.

3) Memory Mangement:
* Arrays do not need extra memory
* Linkedlist require because of refercne pointers

               Linkedlist    arrays
Search           O(N)         O(1)
Insert @start    O(1)         O(N)
Insert @end      O(N)         O(1)
waste space      O(N)         0
