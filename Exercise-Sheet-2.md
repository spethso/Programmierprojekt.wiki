# Exercise Sheet: Foundations of Object Usage

In this exercise sheet, you will practice the instantiation and basic usage of objects based on a given API.


## Exercise: Pet Adoption Center

In this exercise, we will use the Pet Adoption Center API to manage different pets and their adopters.

### API Description

The Pet Adoption Center API provides three classes to manage pets, adopters, and adoptions.

#### Pet Class

The `Pet` class represents a pet in the adoption center. It has the following operations:

- `Pet(String name, int age, String breed)`: A constructor to create a new Pet object with the given name, age, and breed.
- `String getInfo()`: Returns a string with the pet's name, age, and breed.
- `boolean isAdopted()`: Returns a boolean indicating if the pet has been adopted or not.
- `void adopt()`: Changes the pet's adoption status to true.

#### Adopter Class

The `Adopter` class represents a person who adopts a pet. It has the following operations:

- `Adopter(String name, String phone, String email)`: A constructor to create a new Adopter object with the given name, phone, and email.
- `String getInfo()`: Returns a string with the adopter's name, phone, and email.

#### Adoption Class

The `Adoption` class represents a pet adoption. It has the following operations:

- `Adoption(Pet pet, Adopter adopter, Date date)`: A constructor to create a new Adoption object with the given Pet, Adopter, and adoption date.
- `String getInfo()`: Returns a string with the pet's name, the adopter's name, and the adoption date.

### Tasks

1. Create a new Pet object with the name "Buddy", age 3, and breed "Labrador Retriever".
2. Create a new Adopter object with the name "Jane Smith", phone "555-555-5555", and email "janesmith@email.com".
3. Print the pet's info using the `getInfo()` method.
4. Print the adopter's info using the `getInfo()` method.
5. Create a new Adoption object with the previously created Pet and Adopter and the current date.
6. Print the adoption info using the `getInfo()` method.
7. Check if the pet has been adopted using the `isAdopted()` method and print the result.
8. Adopt the pet using the `adopt()` method.
9. Check if the pet has been adopted using the `isAdopted()` method again and print the result.


## Exercise: Student Enrollment System

In this exercise, we will create a Student Enrollment System API that will allow us to manage student enrollment in different courses.

### Classes

1. Student: This class should have the following attributes: name (String), id (String), and a list of enrolled courses (List<Course>). It should also have the following methods:

    - `getInfo()`: Returns a string with the student's name and id.
    - `enroll(Course course)`: Adds a course to the list of enrolled courses.
    - `drop(Course course)`: Removes a course from the list of enrolled courses.
    - `getCourses()`: Returns a list of the student's enrolled courses.

2. Course: This class should have the following attributes: name (String), and a list of enrolled students (List<Student>). It should also have the following methods:

    - `getInfo()`: Returns a string with the course's name.
    - `enroll(Student student)`: Adds a student to the list of enrolled students.
    - `drop(Student student)`: Removes a student from the list of enrolled students.
    - `getStudents()`: Returns a list of the course's enrolled students.

3. Enrollment: This class should have the following attributes: student (Student), course (Course), and grade (double). It should also have the following methods:

    - `getInfo()`: Returns a string with the student's name, the course's name, and the grade.
    - `setGrade(double grade)`: Sets the grade for the enrollment.

### Tasks

1. Instantiate a new Student object with the following information: name: "John Doe", id: "12345".
2. Instantiate a new Course object with the following information: name: "Introduction to Computer Science".
3. Print the information of the Student and the Course.
4. Enroll the student in the course using the `enroll()` method.
5. Print the information of the Student and the Course again to show that the enrollment was successful.
6. Instantiate a new Enrollment object with the previously created Student, Course, and a grade of 3.5.
7. Print the information of the Enrollment.
8. Change the grade of the Enrollment to 4.0 using the `setGrade()` method.
9. Print the information of the Enrollment again to show the updated grade.
10. Create another Course object with the following information: name: "Object-Oriented Programming".
11. Enroll the student in the new course using the `enroll()` method.
12. Print the list of courses that the student is enrolled in using the `getCourses()` method.
13. Print the list of students that are enrolled in the first course using the `getStudents()` method.
14. Drop the student from the first course using the `drop()` method.
15. Print the list of students that are enrolled in the first course again to show that the student was dropped.


**Next Sheet**: [_Understanding and Usage of Given APIs_](Exercise-Sheet-3)