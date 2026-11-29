# Default methods in interface

what is a default method??? so before java 8 java only allowed abstract methods in interfaces, but from java 8 methods inside an interface can have an implementation, they are defined using the default keyword

but what is the need ??? they are introduced for Backward compatibility
before java 8, if we add a new methods to a interface, all the classes that implement this interface were forced to implement these new methods

but issue with this implementation is we can run into diamond problem when we have two interfaces with the same methods which are default in both, and another class in trying to implement from these two class, then we must override the method

whenever a class is implementing a interface and extending another class which have the same method, the class will get the priority, so the implementation of the method will be of the method's implementation

and a default method cannot override a method from object class
