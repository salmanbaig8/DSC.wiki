ADV:
1. Very fast to access O(1)
2. Easy ti implement and use
3. very fast dsc
4. use where we want to add items over and over again and fetch items using indexes
5. Applications: Heap, hashtables

Dis ADV:
1. Have to know the size of array at compile time: its not dynamic dsc
2. if it is full create a bigger array, have to copy value one by one( reconstructing is O(N) operation).
3. It is not able to store items with different types.

Time complexity:
Insertion/remove:
add new item/ remove last -> best case :O(1) 
Insert/remove @particular index  worst case: O(N)