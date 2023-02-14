# Exercise Sheet: Control Flow Structures

In this exercise sheet, you will practice different control flow structures.

## Exercise: Roller Coaster

The `com.example.rollercoaster` includes a `Person` class and a `RollerCoaster` class. 
The `RollerCoaster` class has a `boolean isEligibleToRide(final Person person)` operation that takes a `Person` object and checks if the person is eligible to ride the roller coaster. 
Eligible on their own are persons which are at least 12 years old and 1.5 meters tall. 
Persons which are at least 10 years old but 1.3 meters tall are eligible too but require an adult.
Persons younger than 10 years old or less than 1.3 meters tall are not eligible at all to ride the roller coaster.

### Tasks
1. Impelement the `isElidibleToRide` operation according to the criteria.
2. Discuss whether the operation has difficulties to match the criteria in full detail regarding the return values.
3. Think of a better solution and implement it.


## Exercise: A Strangely Familiar Game 

You are developing a game where players can choose from different characters to play as.
The game should be located in the `com.example.switch` package.
Each character has a unique ability that can be activated by pressing a button. 
The available characters are:

- _Mario_: jumps higher than other characters
- _Luigi_: runs faster than other characters
- _Princess Peach_: floats in the air for a short period of time
- _Bowser_: stomps the ground to stun nearby enemies

You need to implement the ability activation functionality using Java enums first.
We will take a look again at this example later when we learn about inheritance.

### Tasks

1. Create a Java enum called `Character` that contains the following values: `MARIO`, `LUIGI`, `PEACH`, and `BOWSER`. Each value should have a String representation of the character name ("Mario", "Luigi", "Princess Peach", and "Bowser", respectively).
2. Create a Java enum called `Ability` that contains the following values: `JUMP`, `RUN`, `FLOAT`, and `STOMP`. Each value should have a String representation of the ability name ("jump", "run", "float", and "stomp", respectively).
3. Create a `GameCharacter` class with an attribute `character` of type `Character` and an operation `activateAbility`. 
The `activateAbility` operation should provide an `Ability` parameter `ability` and return a message that describes the effect of the ability. 
For example, if the character is `Character.MARIO` and `ability` is `Ability.JUMP`, the message should be "Mario jumps higher than other characters!".
4. In the `activateAbility` operation, use a switch-case statement to determine the effect of the ability based on the provided ability argument. 
If the argument matches the character's ability, return the appropriate message. 
If the ability does not match the character's ability, return a message that indicates that the character does not have that ability.
5. Create several `GameCharacter` objects with different characters and test the `activateAbility` operation with different abilities to ensure that the switch-case statement is working correctly.
6. Re-implement the `activateAbility` logic in an `activateAbilityWithIf` operation using if-else statements. Discuss the pros and cons of both implementations.
7. Add a new character and ability and adapt both operations. 
Discuss how well the programm performs with regard to maintance when adding new characters?


## Exercise: Prime Number Sum

You are tasked with writing a program that generates the sum of the first `n` prime numbers, where `n` is set to 20. A prime number is a number that is only divisible by 1 and itself.

### Tasks

1. Write a Java program that generates the sum of the first 20 prime numbers using a while loop. You may use the `boolean isPrime(int n)` method provided in the code template.
2. Print the sum of the first 20 prime numbers to the console.


## Exercise: Sum of Digits

You are tasked with writing a Java program that includes an operation called `int calculateSumOfDigits(final int number)`. 
The operation takes a positive integer `n` and calculates the sum of its digits. 
For example, the sum of the digits of the number `1234` is `1 + 2 + 3 + 4 = 10`.
Pay attention to potential preconditions.

### Tasks

1. Implement the `calculateSumOfDigits` operation to calculate the sum of the digits of the number `867194` using a while loop.
2. Print the sum of the digits calculated by the `calculateSumOfDigits` operation to the console.
3. Implement an operation `Set<Integer> calculateReverseSumOfDigits(final int number)` which reverse engineers the potential numbers which `number` is the sum of the digits for and returns them as a set.

### Note

You may assume that the input integer is positive.


## Exercise: Number Guesser

You are tasked with writing a Java program that generates a random number between 1 and 100, and allows the user to guess the number. 
The program should provide feedback to the user after each guess, telling them whether their guess was too high or too low. 
The program should also keep track of the number of guesses the user has made.
_Note_: Google how to generate a random number and how to prompt the user for input in the standard command line.

### Tasks

1. Write a Java program that generates a random number between 1 and 100 and stores it in a variable.
2. Write a Java program that prompts the user to guess the number and reads the guess from the console.
3. Write a Java program that uses a do-while loop to repeatedly prompt the user to guess the number until they guess correctly.
4. Write a Java program that provides feedback to the user after each guess, telling them whether their guess was too high or too low.
5. Write a Java program that keeps track of the number of guesses the user has made and displays it to the user after they guess correctly.





**Next Sheet**: [_Error Identification_](Exercise-Sheet-5)