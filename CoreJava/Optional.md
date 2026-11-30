# Optional class

Optional is a special class in Java that may or may not contain a value, its main purpose is to help us reduce the chances of running into Null pointer exceptions and make our code safer and more readable

Lets consider a scenarios where there is a possibility for a method to return null, but people or developers forget sometimes to add null pointer checks using this method, we kind of have to remind them to use it somehow

if we use the Optional as return type, then the developer is reminded that this function return an optional, so we have to add null pointer check here

methods in Optional

1. isPresent() - returns true if an object is present inside optional, else false
2. of() - wraps an object inside optional
3. empty() - creates a empty optional with the internal object as null
4. get() - returns the object inside optional
5. ifPresent() - executes a given action only if the object inside optional is not null, this accepts one argument which is the consumer functional interface
6. orElse() - accepts a new object that is the same as that we given to optional class, this is kind of is the object inside optional is not null, return that object, or just give me the object that i am passing as an argument to this orElse method
7. orElseGet() - return the internal object if present, else calls a supplier to generate the default value
8. orElseThrow() - return the internal object if present, else throw an exception which we give using a supplier
9. ofNullable - it is the same as the of() method but it can accept null values as well
