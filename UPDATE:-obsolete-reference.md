When implementing Stacks with arrays, we have to deal with obsolete-references:

Item itemToPop = this.stack[--numberOfItems] so after we get the item we should set the array slot to be null in order to aboid obsolete-references!

So let's use this line of code right after getting the item from the stack:

this.stack[numberOfItems]=null;

So what was the problem? The problem is that the items popped off the stack will not be garbage collected even when the program has no reference to the array itself (so the stack representation). So an obsolete reference is a simple reference that will never be dereferenced again!

