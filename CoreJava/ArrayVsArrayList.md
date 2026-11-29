# Array and Arraylist

array : int[] numbers = new int[3]

for arrays, the side should be given at the time of declaration
size - numbers.length
fetching - numbers[i]
delete - not allowed, size is fixed
update - numbers[i] = updatedElement
print all elements - loop and print

```ArrayList : ArrayList<Integer> numbersList = new ArrayList<>();```

size - numbersList.size()
fetching - numbersList.get(2)
delete - numbersList.remove(0)
update - numbersList.set(i,updated Element)
print all elements - System.out.println(numbersList)//this works because internally numbersList.toString() method is called which returns the list as a string

arrayList is an implementation of the List class which inturn implements collections class, because of this we have access to multiple method, one of which is the stream functionality, using which we can perform many operations on our list

here the size is not mandatory, because it is dynamic, updates as you add or remove elements from the list, arraylist does not support primitive data types, only the wrapper classes of the data type or objects can only be stored in the arraylist

the default size of the arraylist is 10, whenever the size limit is reached, the array list size increases by 50%, so internally new memory location which has this space will be allocated and all our current elements are copied there
