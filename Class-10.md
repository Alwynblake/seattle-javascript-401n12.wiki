A stack is a data structure that consists of Nodes. Each Node references the next node in the stack, but does not reference it’s previous.
Common terminology for a stack is
1.	Push - Nodes or items that are put into the stack are pushed
2.	Pop - Nodes or items that are removed from the stack are popped
3.	Top - This is the top of the stack.
4.	Peek - When you Peek you will view the Top node in the stack. If the stack is empty, and you don’t Peek, you will receive a NullReferenceException if you attempt to Pop.
Pushing a node onto a stack will be an O(1) operation. This is because it takes the same amount of time, no matter how many nodes you have in the stack.
## Pseudo code:
•	ALOGORITHM Push(node)
•	//INPUT <-- Node to add
•	// OUTPUT <-- none
•	node.Next <-- Top
•	Top <-- node

Popping a node off a stack the action of removing a node from the top. When conducting a Pop, the Top node will be re-assigned to the node that lives below and the Top node is returned to the user.

## Pseudo code:
•	ALGORITHM Pop()
•	// INPUT <-- No input
•	/ OUTPUT <-- Top Node of stack
•	Node temp <-- Top
•	Top <-- Top.Next
•	temp.Next <-- null
•	return temp

When conducting a Peek, you will only be viewing the Top node of the stack. Traditionally, you always want to Peek before conducting a Pop. This will ensure that you do not receive a NullExceptionError on your Pop action.

## Pseudo code:
•	ALGORITHM Peek()
•	// INPUT <-- none
•	// OUTPUT <-- Node of top of stack
•	return Top


### Queue
1.	Enqueue - Nodes or items that are added to the queue.
2.	Dequeue - Nodes or items that are removed from the queue.
3.	Front - This is the front/first node of the queue.
4.	Rear - This is the rear/last node of the queue.
5.	Peek - When you Peek you will view the Top node in the stack. If the stack is empty, and you don’t Peek, you will receive a NullReferenceException.
Enqueue O(1)
When you add an item to a queue, you use the Enqueue action. This is done with an O(1) operation in time because it does not matter how many other items live in the queue, it takes the same amount of time to perform the operation.

Dequeue O(1)
When you remove an item from a queue, you use the Dequeue action. This is done with an O(1) operation in time because it doesn’t matter how many other items are in the queue, you are still always removing the Front node of the queue.

Peek O(1)
When conducting a Peek, you will only be viewing the Front node of the stack. Traditionally, you always want to Peek before conducting a Dequeue. This will ensure that you do not receive a NullExceptionError on your Dequeue action.
Code

