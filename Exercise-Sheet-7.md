# Excercise Sheet: Object-oriented programming

In this exercise sheet, you will learn to develop object-oriented source code to solve various tasks. 

## Exercise: Library Management System

You have been tasked with building a library management system. The system should allow users to borrow books, return books, and search for books in the library.

### Requirements

1. A `Book` class should be defined with the following attributes:
   - `title` (String)
   - `author` (String)
   - `isbn` (String)
2. A `LibraryItem` class should be defined with the following attributes:
   - `itemNumber` (int)
   - `borrower` (String)
3. A `Library` class should be defined which has the following capabilities:
   - Add books to the library
   - Borrow a book from the library
   - Return a book to the library
   - Search for a book in the library

### Implementation

1. The `LibraryItem` class should implement `Comparable<LibraryItem>`, which allows it to be sorted by item number.
2. The `Book` class should inherit from `LibraryItem`.
3. The `Library` class should contain a `List<LibraryItem>` to store the books in the library. Use composition to achieve this.
4. The `Library` class should have an operation to add a book to the library. Use a generic operation to ensure that only `Book` objects can be added to the library.
5. The `Library` class should have an operation to borrow a book. When a book is borrowed, the `borrower` attribute of the `LibraryItem` object should be set to the name of the borrower.
6. The `Library` class should have an operation to return a book. When a book is returned, the `borrower` attribute of the `LibraryItem` object should be set to `null`.
7. The `Library` class should have an operation to search for a book by its `title` or `author`. Use polymorphism to achieve this. The search operation should return a list of `Book` objects that match the search criteria.
8. The `Library` class should have an operation to sort the books by item number. Use the `Collections.sort()` operation to achieve this.

### Example Usage

```java
// Create a new library
Library library = new Library();

// Add some books to the library
library.addBook(new Book("The Hobbit", "J.R.R. Tolkien", "123456789"));
library.addBook(new Book("To Kill a Mockingbird", "Harper Lee", "987654321"));

// Borrow a book from the library
library.borrowBook("The Hobbit", "Alice");

// Search for a book in the library
List<Book> searchResults = library.search("To Kill a Mockingbird");

// Return a book to the library
library.returnBook("The Hobbit");
```

## Exercise: Inheritance (Animals)

### Part 1: Animal Inheritance

Consider the following hierarchy of animal classes:

* Animal
  * Mammal
    * Cat
    * Dog
  * Bird
    * Eagle
    * Pigeon

#### Tasks


1. Create an `Animal` class that has a `name` field and a `speak` operation that prints `"Hello, I'm an animal"` to the console.
2. Create a `Mammal` class that inherits from `Animal` and adds a `breed` field.
3. Create a `Bird` class that inherits from `Animal` and adds a `wingspan` field.
4. Create `Cat`, `Dog`, `Eagle`, and `Pigeon` classes that inherit from `Mammal` and `Bird` respectively, and add a `color` field to each.
5. Override the `speak` operation in each subclass to print a message specific to the animal type. For example, the `speak` operation in the `Cat` class should print `"Meow!"`.

### Part 2: Zoo

Now, imagine you are creating a zoo simulation. In addition to the animal hierarchy above, you want to represent different types of enclosures. You decide to create a `Zoo` class to manage the animals and enclosures.

#### Tasks

1. Create a `Zoo` class that has an `ArrayList` of `Animal` objects and a `displayAnimals` operation that prints the name and type of each animal in the zoo to the console.
2. Add operations to the `Zoo` class to add and remove animals from the zoo.
3. Create an `Enclosure` interface with operations for adding and removing animals from the enclosure.
4. Create a `MammalEnclosure` class that implements the `Enclosure` interface and only allows `Mammal` objects to be added.
5. Create a `BirdEnclosure` class that implements the `Enclosure` interface and only allows `Bird` objects to be added.
6. Add operations to the `Zoo` class for adding and removing enclosures. 

### Part 3: Challenge

For a challenge, consider adding a `Fish` class to the animal hierarchy and a corresponding `FishEnclosure` class that implements the `Enclosure` interface and only allows `Fish` objects to be added. Update the `Zoo` class to allow for `FishEnclosure` objects and add a `displayEnclosures` operation that prints the names and types of each enclosure in the zoo to the console.

## Exercise: Inheritance (Vehicles)

### Tasks

Create a set of classes to represent different types of vehicles. All vehicles have a make, model, year, and weight. Some vehicles also have additional attributes. For example, a car has a number of doors and a truck has a cargo capacity. You should use inheritance to create a hierarchy of vehicle classes, with a base class representing the common attributes and operations, and derived classes representing the specific types of vehicles.

1. Create an abstract class called "Vehicle" with the following attributes and operations:
- `make`: a string representing the make of the vehicle
- `model`: a string representing the model of the vehicle
- `year`: an integer representing the year the vehicle was made
- `weight`: a double representing the weight of the vehicle in pounds
- a constructor to initialize these attributes
- abstract operations: `getFuelType()` and `getMileage()`

2. Create a subclass of "Vehicle" called "Car" with the following additional attributes and operations:
- `doors`: an integer representing the number of doors on the car
- a constructor to initialize these attributes
- an implementation of the `getFuelType()` operation that returns "gasoline" 
- an implementation of the `getMileage()` operation that returns the mileage of the car

3. Create a subclass of "Vehicle" called "Truck" with the following additional attributes and operations:
- `cargoCapacity`: a double representing the maximum weight of cargo that the truck can carry in pounds
- a constructor to initialize these attributes
- an implementation of the `getFuelType()` operation that returns "diesel"
- an implementation of the `getMileage()` operation that returns the mileage of the truck

4. Create a subclass of "Car" called "SportsCar" with the following additional attributes and operations:
- `hasSpoiler`: a boolean representing whether the sports car has a spoiler or not
- a constructor to initialize these attributes
- an implementation of the `getMileage()` operation that returns a higher mileage value than the parent class

5. Create a main class that creates instances of each class and prints out their attributes.

## Exercise: Composition (Bookshelf and Book Class)

Create a `Bookshelf` class that represents a collection of books. The `Bookshelf` class should have the following properties:

- A list of books (use an ArrayList to store the books)
- A maximum capacity (number of books that the bookshelf can hold)

The `Bookshelf` class should also have the following operations:

- An operation to add a book to the bookshelf. If the bookshelf is already at maximum capacity, the operation should print an error message and not add the book.
- An operation to remove a book from the bookshelf. If the bookshelf is empty, the operation should print an error message and not remove a book.
- An operation to get the total number of pages of all the books on the bookshelf.

Create a `Book` class that represents a book. The `Book` class should have the following properties:

- A title
- An author
- A number of pages

The `Book` class should also have the following operations:

- A constructor that takes in the title, author, and number of pages as arguments.
- Getter operations for the title, author, and number of pages properties.

Finally, create a `main` operation that creates a `Bookshelf` object and adds several `Book` objects to it. The `main` operation should also call the `getNumPages` operation of the `Bookshelf` object and print the total number of pages of all the books on the bookshelf.

### Bonus

Implement an operation in the `Book` class that checks whether two books are equal. Two books are considered equal if they have the same title, author, and number of pages.

## Exercise: Polymorphism (Employee)

Create a Java program that demonstrates the use of polymorphism in object-oriented programming in the context of an employee management system. The program should consist of the following classes:

1. An abstract class called `Employee` that has the following attributes:

   - `String name`: the name of the employee.
   - `double salary`: the salary of the employee.

   The `Employee` class should also have an abstract operation called `calculatePay()` that returns the pay for the employee based on their salary.

2. Two subclasses that extend the `Employee` class:

   - `SalariedEmployee` that has a constructor that takes a `name` and `salary` parameter, and implements the `calculatePay()` operation to return the employee's salary divided by 12 (for monthly pay).
   - `HourlyEmployee` that has a constructor that takes a `name` and `hourlyRate` parameter, and an additional attribute `hoursWorked`, and implements the `calculatePay()` operation to return the employee's hourly rate times the hours worked.

3. A `PayrollSystem` class that contains a `main()` operation. In the `main()` operation, create an array of `Employee` objects that includes one `SalariedEmployee` and one `HourlyEmployee`. Loop through the array and call the `calculatePay()` operation for each object, and print the name of the employee and their pay to the console.

The output of your program should look like the following:

```
John Smith: $4000.00
Jane Doe: $800.00
```

## Exercise: Generics and Collections (Shopping Cart)

Create a class `ShoppingCart` which represents a shopping cart for an online store, using Generics to allow the type of items to be specified at runtime. This shopping cart should support the following operations:

1. `void addItem(T item)`: Adds the specified item to the cart.
2. `void removeItem(T item)`: Removes the specified item from the cart.
3. `void clearCart()`: Removes all items from the cart.
4. `int getCartSize()`: Returns the number of items in the cart.
5. `boolean contains(T item)`: Returns true if the cart contains the specified item.
6. `List<T> getCartItems()`: Returns a List containing all the items in the cart.

In addition to these operations, `ShoppingCart` should have a constructor that creates an empty cart.

To test your implementation, write a class `Main` that does the following:

1. Creates an instance of the `ShoppingCart` class, specifying a type parameter of `Product`.
2. Creates several `Product` objects and adds them to the cart.
3. Calls the `getCartSize` operation and prints the result.
4. Calls the `contains` operation to check if a specific item is in the cart and prints the result.
5. Calls the `removeItem` operation to remove a specific item from the cart.
6. Calls the `getCartItems` operation to get a list of all the items in the cart and prints the result.

**Next Sheet**: [Modelling (e.g., UML class diagram)_](Exercise-Sheet-8)