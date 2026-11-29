# How to create a immutable class

what does immutable means, once the object is created the values of the member variables should not be changed

1. remove setter methods : by removing setter methods, you remove the change of updating the fields

2. make every variable private : even though you have removed the setter methods, if the fields are public, then we can change them from outside

3. make all fields final : lets say there are some methods in our class that are modifying our variables, we dont want them to change, so make them final

4. make the class final : lets say some other class is extending our class and adding some more variables which are mutable, then our class becomes immutable(by definition of immutability child classes should be immutable as well)

5. if mutable fields are present : in case some mutable objects are present in our member variables, be safe when you return the value, because if returned the address, then the values inside this mutable object can be changed, so instead of returning the actual object, return a copy, same while creating as well, lets say we are creating our class's object and giving the mutable object in the constructor as a variable lets say

MutableClass mutableObject = new MutableClass(field1,field2)
ImmutableClass immutableObject = new ImmutableClass(field1, field2, mutableObject)

now lets say, we have changed the values of the mutableObject like

mutableObject.setField1(field1')

now the actual object inside our immutable class also changes, so instead of directly assigning the object in the constructor, create a copy of the object and assing that object
