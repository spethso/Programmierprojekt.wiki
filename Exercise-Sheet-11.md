# Excercise Sheet: Testing with JUnit

In this exercise sheet, you will learn to test source code with JUnit to solve various exercises. 

## Exercise: Testing with JUnit 1

# Exercise: Testing with JUnit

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

4. Add more test cases to the `ArrayUtilitiesTest` class to test the remaining operations in the `ArrayUtilities` class.
Add more test cases to the ArrayUtilitiesTest class to test the remaining operations in the ArrayUtilities class, including:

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