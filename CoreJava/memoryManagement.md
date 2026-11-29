# memory management

method area : the blue print of the class is stored in the method area, if static variables are there, then their values are stored, for non static ones, only the variable name is stored

![alt text](DB/memoryManagement1.png)

heap memory : objects are stored in the heap memory, strings that are created with new key word, any other object

stack memory : local variables are stored in the stack memory, but i said heap memory stores the objects, then what do we store in the stack memory if an object is created in local, so answer is the object is created in the heap memory, and in the stack memory its reference is stored

each method has its own stack frame, so the local variables in each method are present in the designated stack frame

PC Register : every thread in java has its own small memory block, and its only job is to store the address of the instruction the thread is currently executing

Native Method Stack : native methods are the ones that are written in some other language but integrated in the JDK, so whenever these type of methods are called, the native method stack comes into play
