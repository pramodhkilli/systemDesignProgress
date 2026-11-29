# Hashmap internals

what is a hashmap ??? it is a key value store

so how do we store these ???? lets say we have an array of nodes, each node is a key value pair, but we have to achieve a O(1) time complexity for insertion, deletion and updating, how can we do that

so we can achieve this by using the hashCode method, the hashCode generates a hash, and we kindoff cut it down to map an index in the array(n-1 & hash), then we store the node there

node is kind of a linkedlist node, which has pointer to next, when collision happens we have to store the node at the tail and extend the tail

collision is when a two seperate or different keys generate the same index in our hashing and indexing logic, in that case we add the node to the tail

deletion : same as insertion, we generate the hashcode, then go to that index, and loop through the linkedlist to match the key, and remove it, but we have to handle attaching the severed linkedlist to the body, so we kind of store the prev in our looping logic, and when we hit the node with our key, we make the prev->next = cur->next this kind of logic

search : search is simple and similar to insertion logic, we generate the hashcode and index, go to that index, and loop through the linkedlist and match the keys in the node, when matched return the value of that node

important things to remember are the array size is by default 16, and the linkedlist gets kind of converted to a BST when the size of the linkedlist hits 8
