# Excercise Sheet: Object-oriented programming

In this exercise sheet, you will learn to develop object-oriented source code to solve various tasks. 

## Exercise: Inheritance

### Part 1: Animal Inheritance

Consider the following hierarchy of animal classes:

* Animal
  * Mammal
    * Cat
    * Dog
  * Bird
    * Eagle
    * Pigeon

### Tasks

1. Create a `Animal` class that has a `name` field and a `speak` method that prints `"Hello, I'm an animal"` to the console.
2. Create a `Mammal` class that inherits from `Animal` and adds a `breed` field.
3. Create a `Bird` class that inherits from `Animal` and adds a `wingspan` field.
4. Create `Cat`, `Dog`, `Eagle`, and `Pigeon` classes that inherit from `Mammal` and `Bird` respectively, and add a `color` field to each.
5. Override the `speak` method in each subclass to print a message specific to the animal type. For example, the `speak` method in the `Cat` class should print `"Meow!"`.

### Part 2: Zoo

Now, imagine you are creating a zoo simulation. In addition to the animal hierarchy above, you want to represent different types of enclosures. You decide to create a `Zoo` class to manage the animals and enclosures.

### Tasks

1. Create a `Zoo` class that has an `ArrayList` of `Animal` objects and a `displayAnimals` method that prints the name and type of each animal in the zoo to the console.
2. Add methods to the `Zoo` class to add and remove animals from the zoo.
3. Create a `Enclosure` interface with methods for adding and removing animals from the enclosure.
4. Create a `MammalEnclosure` class that implements the `Enclosure` interface and only allows `Mammal` objects to be added.
5. Create a `BirdEnclosure` class that implements the `Enclosure` interface and only allows `Bird` objects to be added.
6. Add methods to the `Zoo` class for adding and removing enclosures. 

### Part 3: Challenge

For a challenge, consider adding a `Fish` class to the animal hierarchy and a corresponding `FishEnclosure` class that implements the `Enclosure` interface and only allows `Fish` objects to be added. Update the `Zoo` class to allow for `FishEnclosure` objects and add a `displayEnclosures` method that prints the names and types of each enclosure in the zoo to the console.
