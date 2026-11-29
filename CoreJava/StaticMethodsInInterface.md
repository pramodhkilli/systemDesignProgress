# Static methods in interface

whyy?? we might have some scenarios where we want to store the methods to the interface itself and does not want the child classes to override it or something, in those cases we use the static methods

1. static methods belong to the interface, not the child classes
2. static methods cannot be overriden
3. an interface can have multiple static methods
4. static methods must have a body, because no child class will be giving the body as it is not possible
5. static methods can call other static methods but not a default method
6. static methods can be invoked by using the interface name
