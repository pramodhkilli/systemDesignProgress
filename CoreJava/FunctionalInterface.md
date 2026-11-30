# Functional Interface

It is an interface that contains exactly one abstract(unimplemented) method making it suitable for use with lambda expressions

a functional interface can have as many default methods and static methods inside it, but it should have only 1 abstract method

to restrict a class from having multiple abstract methods, we can use the annotation @FunctionalInterface, this highlights when we try to create more than one abstract method or leave the class with no abstract methods

Lambda expressions : lambda expressions are a concise way to represent an implementation of a functional interface using a short, readable syntax, they are designed to reduce a lot of boiler plate code

![alt text](DB/FunctionalInterface1.png)

so without creating child classes how can we create objects of vehicle, it is shown above, these are called anonymous inner classes, we will just override the method inside this, this acts as a anonymous class and creates the object

now as we already know that there is only a single method inside the interface that is abstract, do we need the whole method name and all in the above way?? noo, that is where the lambda expressions comes into picture

Vehicle v1 = () -> {System.out.println("Car Engine Started");};

that's it, you dont need to specify the method name or even give the new vehicle syntax as well

if single parameter is there

Square s1 = (number) -> {
    return number * number;
};

in this case this can also be written as

Square s1 = number -> {
    return number*number;
};

as there is only single line, we can remove the curly braces as well, but if the single line is a return statement, we have to remove the return keyword as well

Square s1 = number -> number*number

some important functional interafaces

1. Predicate : it has the method test, which accept an argument same as the data type during creation of the predicate

    ```Predicate<Integer> p = (num) -> num%2==0```
    ```p.test(1)```

2. Function : this accepts two data types, one to accept and one to return, basically transforms one data into other

    ```Function<String,Integer> f = (str) -> str.length();```
    ```f.apply("pramodh")```

3. Consumer : accepts some data, but returns nothing
    ```Consumer<String> c = (str) -> System.out.println(str);```
    ```c.accept("pramodh");```

4. Supplier : does not take any input, but returns some value

    ```Supplier<Integer> s = () -> Math.Random();```
    ```s.get()```
