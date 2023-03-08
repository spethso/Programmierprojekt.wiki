# Excercise Sheet: Object-oriented programming

In this exercise sheet, you will learn to develop object-oriented source code to solve various tasks. 

## Exercise: Inheritance (Animals)

### Part 1: Animal Inheritance

Consider the following hierarchy of animal classes:

* Animal
  * Mammal
    * Cat
    * Dog

#### Tasks


1. Create an `Animal` class that has a `name` field and a `speak` operation that prints its name with `System.out.format("I am %s and I am an animal.%n", name);` to the console. Provide also a getter operation for the name.
2. Create a `Mammal` class that inherits from `Animal` and adds a `breed` field of type `String`. Override the `speak` operation to print also the breed. Provide also a getter operation for the breed.
4. Create `Cat` and `Dog` classes that inherit from `Mammal`.
5. Override the `speak` operation in each subclass to print a message specific to the animal type in addition to the prints of the parent class. For example, the `speak` operation in the `Cat` class should also print `"Meow!"`.
6. Implement an operation `meow` for `Cat` and `bark` for `Dog` to print `"Meow!"` and `"Wuff!"` respectively.

### Part 2: Zoo

Now, imagine you are creating a zoo simulation. In addition to the animal hierarchy above, you a `Zoo` class to manage the animals.
#### Tasks

1. Create a `Zoo` class that has a `Set` of `Animal` objects and a `displayAnimals` operation which lets every animal speak.
2. Implement an operation to add an animal to the zoo and an operation to remove an animal from the zoo.
3. Remove the comment for the code in the `main` operation located in the `Main` and run it to see what happens.

## Exercise: Inheritance (Vehicles)

### Tasks

Create a set of classes to represent different types of vehicles. All vehicles have a make, model, year, and weight. Some vehicles also have additional attributes. For example, a car has a number of doors and a truck has a cargo capacity. You should use inheritance to create a hierarchy of vehicle classes, with a base class representing the common attributes and operations, and derived classes representing the specific types of vehicles.

1. Create an abstract class called `Vehicle` with the following attributes and operations:
- `make`: a string representing the make of the vehicle
- `model`: a string representing the model of the vehicle
- `year`: an integer representing the year the vehicle was made
- `weight`: a double representing the weight of the vehicle in kilos
- a constructor to initialize these attributes
- abstract operations: `String getFuelType()` and `int getMileage()`

2. Create a subclass of `Vehicle` called `Car` with the following additional attributes and operations:
- `doors`: an integer representing the number of doors on the car
- a constructor to initialize these attributes
- an implementation of the `String getFuelType()` operation that returns "electrical" 
- an implementation of the `int getMileage()` operation that returns the mileage of the car. Choose any hard coded value.

3. Create a subclass of `Vehicle` called `Truck` with the following additional attributes and operations:
- `cargoCapacity`: a double representing the maximum weight of cargo that the truck can carry in kilos
- a constructor to initialize these attributes
- an implementation of the `String getFuelType()` operation that returns "diesel"
- an implementation of the `int getMileage()` operation that returns the mileage of the truck. Choose any hard coded value.

4. Create a subclass of `Car` called `SportsCar` with the following additional attributes and operations:
- `hasSpoiler`: a boolean representing whether the sports car has a spoiler or not
- a constructor to initialize these attributes
- an implementation of the `int getMileage()` operation that returns a higher mileage value than the parent class

5. Implement the `main` operation located in the `Main` class to create instances of each vehicle and print their mileage and fuel type. You can additionally print other attributes as well.

## Exercise: Composition (Bookshelf and Book Class)

Create a `Bookshelf` class that represents a collection of books. The `Bookshelf` class should have the following properties:

- A set of books (use an `HashSet` to store the books)
- A maximum capacity (number of books that the bookshelf can hold)

The `Bookshelf` class should also have the following operations:

- An operation to add a book to the bookshelf. If the bookshelf is already at maximum capacity, the operation should throw an `IllegalStateException` and not add the book.
- An operation to remove a book from the bookshelf. If the bookshelf is empty or does not contain the book, the operation should throw an `IllegalStateException`.
- An operation to get the total number of pages of all the books on the bookshelf.

Create a `Book` class that represents a book. The `Book` class should have the following properties:

- A title
- An author
- A number of pages

The `Book` class should also have the following operations:

- A constructor that takes in the title, author, and number of pages as arguments.
- Getter operations for the title, author, and number of pages properties.

Finally, create in the `main` operation a `Bookshelf` object and add several `Book` objects to it. The `main` operation should also call the operation of the `Bookshelf` object to get the total number of pages and print this number.

### Bonus

Implement an operation in the `Book` class that checks whether two books are equal. Two books are considered equal if they have the same title, author, and number of pages.

## Exercise: Polymorphism (Employee)

Create a Java program that demonstrates the use of polymorphism in object-oriented programming in the context of an employee management system. The program should consist of the following classes:

1. An abstract class called `Employee` that has the following attribute:

   - `String name`: the name of the employee.

   The `Employee` class should also have an abstract operation called `calculatePay()` that returns the pay for the employee based on their salary.

2. Two subclasses that extend the `Employee` class:

   - `SalariedEmployee` that has an attribute `double salary` to store the employee's salary, and a constructor that takes a `name` and `salary` parameter. The class implements the `calculatePay()` operation to return the employee's salary divided by 12 (for monthly pay).
   - `HourlyEmployee` that has a constructor that takes a `name`, and `hourlyRate` parameter. Furthermore, the class has the additional attributes `int hoursWorked` for the hours the employee worked and `double hourlyRate` to store the employee's hourly salary. Implements the `calculatePay()` operation to return the employee's hourly rate times the hours worked.

3. A `Main` class that contains a `main()` operation. In the `main()` operation, create a list of `Employee` objects that includes at least one `SalariedEmployee` and at least one `HourlyEmployee`. Loop through the list and call the `calculatePay()` operation for each object, and print the name of the employee and their pay to the console.


## Exercise: Generics and Collections (Shopping Cart)

Create a class `ShoppingCart` which represents a shopping cart for an online store, using Generics to allow the type of items to be specified at runtime. Therefore, the class should support `T` as type parameter on the class level. This shopping cart should support the following operations:

1. `void addItem(T item)`: Adds the specified item to the cart.
2. `void removeItem(T item)`: Removes the specified item from the cart.
3. `void clearCart()`: Removes all items from the cart.
4. `int getCartSize()`: Returns the number of items in the cart.
5. `boolean contains(T item)`: Returns true if the cart contains the specified item.
6. `List<T> getCartItems()`: Returns a List containing all the items in the cart.
7. In addition to these operations, `ShoppingCart` should have a constructor that creates an empty cart.

To test your implementation, implement the `main` operation so that it does the following:

1. Creates an instance of the `ShoppingCart` class, specifying a type parameter of `String`, i.e., providing `String` as the value for the type parmeter.
2. Creates several `String` objects and adds them to the cart.
3. Calls the `getCartSize` operation and prints the result.
4. Calls the `contains` operation to check if a specific item is in the cart and prints the result.
5. Calls the `removeItem` operation to remove a specific item from the cart.
6. Calls the `getCartItems` operation to get a list of all the items in the cart and prints the result.
7. Additionally repeat tasks 1 to 6 with a new `ShoppingCart` instance and another type which is not `String`.


## Exercise: Implementing the Strategy Design Pattern in Java

In this exercise, we will practice implementing the Strategy Design Pattern in Java. We will use a simple example of a game where a player can choose between different weapons to attack an enemy. The player can switch between weapons at runtime, and each weapon has a different attack strategy.
To solve this exercise, create a new package `de.phl.programmierprojekt.strategydesign` and implement the classes in it.

### Tasks

1. Create an interface called `AttackStrategy` with a single operation called `attack()`. This operation should take no arguments and return void.

2. Create three classes that implement the `AttackStrategy` interface: `SwordAttackStrategy`, `AxeAttackStrategy`, and `BowAttackStrategy`. Each class should have its own implementation of the `attack()` operation. For example, `SwordAttackStrategy` might use a sword to attack, while `BowAttackStrategy` might use a bow and arrow. As implementation, print out the respective attack on the console, e.g., "A mighty sword attack!" for the `SwordAttackStrategy`.

3. Create a class called `Player` that has a private attribute of type `AttackStrategy` and a public operation called `attack()`. This operation should simply call the `attack()` operation of the current attack strategy object.

4. Add a public operation to the `Player` class called `changeAttackStrategy(final strategy AttackStrategy)`. This operation should take an argument of type `AttackStrategy` and set the attribute to this value.

5. In the `main()` operation, create a `Player` object and set its attack strategy to a `SwordAttackStrategy`. Then, call the `attack()` operation of the `Player` object. Verify that the correct attack strategy is used.

6. Change the attack strategy of the `Player` object to an `AxeAttackStrategy`. Call the `attack()` operation again and verify that the correct attack strategy is used.

7. Change the attack strategy of the `Player` object to a `BowAttackStrategy`. Call the `attack()` operation again and verify that the correct attack strategy is used.

8. Create a new class called `Enemy` with a public operation called `takeDamage(int damage)`. This operation should simply print a message to the console indicating that the enemy has taken the given amount of damage.

9. Modify the `attack()` operation of the `Player` class to take an argument of type `Enemy`. When the `attack()` operation is called, it should call the `takeDamage()` operation of the `Enemy` object, passing in a random value between 1 and 10 as the amount of damage.

10. Create a `Main` class. In the `main()` operation, create an `Enemy` object and pass it to the `attack()` operation of the `Player` object. Verify that the enemy takes damage, and that the correct attack strategy is used.

Congratulations, you have successfully implemented the Strategy Design Pattern in Java!


**Next Sheet**: [_Modelling (e.g., UML class diagram)_](Exercise-Sheet-8)