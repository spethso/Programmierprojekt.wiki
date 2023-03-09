# Excercise Sheet: Testing with JUnit

In this exercise sheet, you will learn to test source code with JUnit to solve various exercises. 

## Exercise: Testing an Email Address Validator with JUnit

In this exercise, you will write a JUnit test suite for a Java class named `EmailAddressValidator`, which provides an operation to validate an email address.

1. In the `EmailAddressValidator` class, located in the package `de.phl.programmierprojekt.email`, implement the email address validation logic as per the following requirements:

- An email address must contain a single "@" character.
- The "@" character cannot be the first or last character in the email address.
- The email address must have a valid top-level domain (e.g., ".com", ".edu", ".org").
- The email address cannot contain any spaces.

2. Create a new Java file named `EmailAddressValidatorTest.java` in the respective test folder in your maven project, and write test cases for the `validate` operation in the `EmailAddressValidator` class. You should include test cases that cover the following scenarios:

- Valid email addresses that meet all of the validation requirements.
- Invalid email addresses that fail one or more of the validation requirements, such as email addresses with multiple "@" characters, or email addresses with invalid top-level domains.
- Edge cases, such as email addresses with only one character, or email addresses with the longest possible length.

Your implementation can be wrong at first and be repaired over time by identifying bugs via testing.

3. Run the JUnit test suite, and ensure that all tests pass.

4. Add more test cases to the `EmailAddressValidatorTest` class to cover additional edge cases and scenarios that you think may not have been covered in step 3.

Make sure that your test cases are well-organized, easy to read, and cover all possible scenarios for the `validate` operation in the `EmailAddressValidator` class.

## Exercise: Testing an ArrayUtilities with JUnit

In the package `de.phl.programmierprojekt.arrayutils`, you will find the `ArrayUtilities` class that contains various utility operations for working with arrays. Your task is to write a JUnit test suite that thoroughly tests all of the operations in this class.

1. Create a new Java file named `ArrayUtilitiesTest.java` in the maven project's test folder and write test cases for the sum operation in the `ArrayUtilities` class.

2. Run the JUnit test suite, and ensure that all tests pass.

4. Add more test cases to the `ArrayUtilitiesTest` class to test the remaining operations in the `ArrayUtilities` class:

  * A test case for the reverse operation that tests an empty array.

  * A test case for the reverse operation that tests an array with a single element.

  * A test case for the sum operation that tests an empty array, if not already done in task 1.

  * A test case for the contains operation that tests an array that does not contain the specified value.

  * A test case for the contains operation that tests an empty array.

  * A test case for the contains operation that tests an array with a single element.

5. Add more test cases to the `ArrayUtilitiesTest` class to test edge cases and corner cases for the operations.

  * A test case for the reverse operation that tests an array with an odd number of elements.

  * A test case for the reverse operation that tests an array with an even number of elements.

  * A test case for the sum operation that tests an array with negative numbers if not already done in task 1.

  **Next Sheet**: [_Identify errors and classify them into error classes (e.g., static dynamic errors)_](Exercise-Sheet-11)