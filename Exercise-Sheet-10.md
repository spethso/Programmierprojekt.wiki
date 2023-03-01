# Excercise Sheet: Testing with JUnit

In this exercise sheet, you will learn to test source code with JUnit to solve various exercises. 

## Exercise: Testing an Email Address Validator with JUnit

In this exercise, you will write a JUnit test suite for a Java class named `EmailAddressValidator`, which provides an operation to validate an email address.

1. Create a new Java project in your favorite IDE, and create a new Java file named `EmailAddressValidator.java`.

2. In the `EmailAddressValidator` class, implement the email address validation logic as per the following requirements:

- An email address must contain a single "@" character.
- The "@" character cannot be the first or last character in the email address.
- The email address must have a valid top-level domain (e.g., ".com", ".edu", ".org").
- The email address cannot contain any spaces.

3. Create a new Java file named `EmailAddressValidatorTest.java`, and write test cases for the `validate` operation in the `EmailAddressValidator` class. You should include test cases that cover the following scenarios:

- Valid email addresses that meet all of the validation requirements.
- Invalid email addresses that fail one or more of the validation requirements, such as email addresses with multiple "@" characters, or email addresses with invalid top-level domains.
- Edge cases, such as email addresses with only one character, or email addresses with the longest possible length.

4. Run the JUnit test suite, and ensure that all tests pass.

5. Add more test cases to the `EmailAddressValidatorTest` class to cover additional edge cases and scenarios that you think may not have been covered in step 3.

6. Refactor the `validate` operation in the `EmailAddressValidator` class to improve its performance, and ensure that all of the tests still pass.

Make sure that your test cases are well-organized, easy to read, and cover all possible scenarios for the `validate` operation in the `EmailAddressValidator` class.

## Exercise: Testing an ArrayUtilities with JUnit

Suppose you are tasked with writing a class named `ArrayUtilities` that contains various utility operations for working with arrays. Your task is to write a JUnit test suite that thoroughly tests all of the operations in this class.

1. Create a new Java project in your favorite IDE, and create a new Java file named `ArrayUtilities.java` with the following code:

```java
public class ArrayUtilities {
    public static int[] reverse(int[] arr) {
        int[] result = new int[arr.length];
        for (int i = 0; i < arr.length; i++) {
            result[i] = arr[arr.length - i - 1];
        }
        return result;
    }

    public static int sum(int[] arr) {
        int sum = 0;
        for (int i = 0; i < arr.length; i++) {
            sum += arr[i];
        }
        return sum;
    }

    public static boolean contains(int[] arr, int value) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == value) {
                return true;
            }
        }
        return false;
    }
}
```

2. Create a new Java file named `ArrayUtilitiesTest.java` and write test cases for the following operations in the `ArrayUtilities` class:

```java
import org.junit.Test;
import static org.junit.Assert.*;

public class ArrayUtilitiesTest {
    @Test
    public void testReverse() {
        int[] arr = {1, 2, 3, 4, 5};
        int[] expected = {5, 4, 3, 2, 1};
        int[] result = ArrayUtilities.reverse(arr);
        assertArrayEquals(expected, result);
    }

    @Test
    public void testSum() {
        int[] arr = {1, 2, 3, 4, 5};
        int expected = 15;
        int result = ArrayUtilities.sum(arr);
        assertEquals(expected, result);
    }

    @Test
    public void testContains() {
        int[] arr = {1, 2, 3, 4, 5};
        int value = 3;
        boolean expected = true;
        boolean result = ArrayUtilities.contains(arr, value);
        assertEquals(expected, result);
    }
}
```

3. Run the JUnit test suite, and ensure that all tests pass.

4. Add more test cases to the `ArrayUtilitiesTest` class to test the remaining operations in the `ArrayUtilities` class:

  * A test case for the reverse operation that tests an empty array.

  * A test case for the reverse operation that tests an array with a single element.

  * A test case for the sum operation that tests an empty array.

  * A test case for the contains operation that tests an array that does not contain the specified value.

  * A test case for the contains operation that tests an empty array.

  * A test case for the contains operation that tests an array with a single element.

5. Add more test cases to the `ArrayUtilitiesTest` class to test edge cases and corner cases for the operations.

  * A test case for the reverse operation that tests an array with an odd number of elements.

  * A test case for the reverse operation that tests an array with an even number of elements.

  * A test case for the sum operation that tests an array with negative numbers.

  **Next Sheet**: [_Identify errors and classify them into error classes (e.g., static dynamic errors)_](Exercise-Sheet-11)