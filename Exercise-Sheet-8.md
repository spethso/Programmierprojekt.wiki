# Excercise Sheet: Object-oriented programming

In this exercise sheet, you will learn to develop object-oriented source code to solve various tasks. 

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

### Task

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

Make sure to follow the rules for clean code and use appropriate naming conventions for classes and operations.

## Exercise: Inheritance (Computer Game)

### Task

Create a set of classes to represent a simple computer game. The game should have a player and a set of enemies. The player should be able to move around the game world, and the enemies should move randomly around the game world and attack the player if they get too close.

1. Create a class called "Player" with the following attributes and operations:
- `position`: a two-dimensional vector representing the player's position in the game world
- `health`: an integer representing the player's current health points
- a constructor to initialize these attributes
- an operation called `move` that takes a two-dimensional vector as a parameter and updates the player's position accordingly
- an operation called `takeDamage` that reduces the player's health by a specified amount

2. Create a class called "Enemy" with the following attributes and operations:
- `position`: a two-dimensional vector representing the enemy's position in the game world
- `health`: an integer representing the enemy's current health points
- a constructor to initialize these attributes
- an operation called `moveRandomly` that updates the enemy's position to a new random location in the game world
- an operation called `attack` that takes a `Player` object as a parameter and reduces the player's health by a specified amount if the player is within a certain distance from the enemy.

3. Create a class called "Game" with the following attributes and operations:
- a `Player` object
- a list of `Enemy` objects
- a constructor that initializes the player and enemy objects
- an operation called `update` that updates the position of all enemies and checks if they are close enough to the player to attack
- an operation called `printStatus` that prints out the current status of the player and enemies.

4. Modify the "Game" class to use composition rather than inheritance. Instead of having the `Game` class inherit from the `Player` and `Enemy` classes, have it contain instances of those classes and delegate operations to them.

5. Create a main class that creates an instance of the `Game` class and runs the game loop. The game loop should update the game state, print out the status, and wait for a short amount of time before repeating.

Make sure to follow the rules for clean code and use appropriate naming conventions for classes and operations. Also, make sure to properly encapsulate the data and operations of each class to minimize coupling between objects.
