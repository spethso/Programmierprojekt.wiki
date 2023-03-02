# Exercise Sheet: Writing own Java classes

In this exercise sheet, you will learn to write your own Java classes (and programs) from scratch.

## Exercise: Social Media Platform

You are tasked with designing a social media platform where users can create profiles, post messages, and follow other users.

### Tasks

1. Create a `User` class with the following properties:
    * `id` (int) - a unique identifier for each user
    * `username` (String) - the user's chosen username
    * `followers` (List of User) - a list of users who follow this user
    * `following` (List of User) - a list of users this user is following
    
2. Create a `Post` class with the following properties:
    * `id` (int) - a unique identifier for each post
    * `text` (String) - the text of the post
    * `author` (User) - the user who authored the post
    * `timestamp` (Date) - the time the post was created
    
3. Add a method to the `User` class called `createPost(final String text)` that creates a new `Post` object and adds it to the list of posts for the user.

4. Add a method to the `User` class called `follow(final User user)` that adds the specified user to the list of users being followed by this user.

5. Add a method to the `User` class called `getTimeline()` that returns a list of all the posts authored by users that this user is following, sorted by timestamp.

6. Create a `SocialMediaPlatform` class with the following properties:
    * `users` (List of User) - a list of all the users on the platform
    * `posts` (List of Post) - a list of all the posts on the platform
    
7. Add a method to the `SocialMediaPlatform` class called `createUser(final String username)` that creates a new `User` object with the specified username, assigns it a unique `id`, and adds it to the list of users on the platform.

8. Add a method to the `SocialMediaPlatform` class called `getPostById(final int id)` that returns the `Post` object with the specified id, or throws a `NoSuchElementException` if no such post exists.

9. Add a method to the `SocialMediaPlatform` class called `getUserById(final int id)` that returns the `User` object with the specified id, or throws a `NoSuchElementException` if no such user exists.

10. Add a method to the `SocialMediaPlatform` class called `getMostFollowedUsers()` that returns a list of the top 10 users with the most followers, sorted by number of followers.

11. Add a method to the `SocialMediaPlatform` class called `getMostActiveUsers()` that returns a list of the top 10 users with the most posts, sorted by number of posts.

12. Create a `Main` class with a `main` method that:
    * creates a new `SocialMediaPlatform` object
    * creates at least 5 `User` objects and adds them to the platform
    * has each user create at least 3 posts
    * has each user follow at least 2 other users
    * calls the `getTimeline` method for each user and prints out the result
    * calls the `getMostFollowedUsers` method and prints out the result
    * calls the `getMostActiveUsers` method and prints out the result.



**Next Sheet**: [_Object-oriented programming_](Exercise-Sheet-7)