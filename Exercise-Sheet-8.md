# Excercise Sheet: Modelling (e.g., UML class diagram)

In this exercise sheet, you will learn to read and write UML class and sequence diagrams to model projects.

## Exercise: Library Management System

You are tasked with designing a Library Management System using object-oriented programming principles in Java. The system should be able to store information about books, authors, library members, and the library. Each book should have a title, an ISBN, an ordered set of authors, and the number of copies available. Each author should have a name, a date of birth, and a sorted set of books they have written. Each member should have a name, a unique ID, and a set of books they have borrowed. The system should also be able to handle multiple libraries, each with its own collection of books, authors, and members.

### Tasks

1. Given the class diagram provided below, add the necessary relationships between the classes using UML notation. Pay attention to roles, multiplicities, and descriptions.

2. Implement the classes for books, authors, members, and libraries in Java. Each class should have appropriate constructors, getters, and setters.

3. Create a main method to test your Library Management System. In your test, create a few libraries, books, authors, and members and perform some borrow and return operations.

### UML Class Diagram

```mermaid
classDiagram
    class Book {
        -title: String
        -isbn: String
        -copies: int
        +borrow(member: Member): void
        +return(member: Member): void
    }

    class Author {
        -name: String
        -dob: Date
    }

    class Member {
        -id: int
        -name: String
        +borrow(book: Book): void
        +return(book: Book): void
    }

    class Library {
        -name: String
        +addBook(book: Book): void
        +addAuthor(author: Author): void
        +addMember(member: Member): void
        +removeBook(book: Book): void
        +removeAuthor(author: Author): void
        +removeMember(member: Member): void
    }
```

## Exercise: Sushi Ordering System

You are tasked with designing a sushi ordering system using object-oriented programming principles in Java. The system should be able to store information about the available sushi dishes and the ingredients used to make them. Each sushi dish should consist of one or more ingredients and a price. The system should also be able to calculate the total cost of an order based on the selected dishes. In addition to this, the system should be able to handle multiple restaurants, each with its own set of sushi dishes and ingredients. In the restaurant, orders can be placed. Each order consits of at least one dish, with the same dish multiple times per order.

### Tasks

1. Given the class diagram provided below, add the necessary relationships between the classes using UML notation.

2. Update the class diagram to include a `Restaurant` class that has a name and a list of sushi dishes and ingredients. Add the necessary associations between the classes to reflect this.

3. One ingredient crucial for sushi is rice. Discuss whether such a constraint can be modelled in UML class diagrams directly.

### UML Class Diagram

```mermaid
classDiagram
    class Ingredient {
        -name: String
        -price: double
    }

    class SushiDish {
        -name: String
        -price: double
        +calculatePrice(): double
    }

    class Order {
        -totalCost: double
        +addDish(dish: SushiDish): void
    }

    class Restaurant {
        -name: String
        +addDish(dish: SushiDish): void
        +addIngredient(ingredient: Ingredient): void
        +removeDish(dish: SushiDish): void
        +removeIngredient(ingredient: Ingredient): void
        +placeOrder(order: Order): void
    }
```


**Next Sheet**: [_Lambdas and Java Streams API_](Exercise-Sheet-9)