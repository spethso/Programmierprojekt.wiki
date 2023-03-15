# Excercise Sheet: Identify errors and classify them into error classes (e.g., static dynamic errors)

In this exercise sheet, you will learn to identify errors in source code and correctly map them to their erorr classes, i.e. lexic, syntax, static semantic, dynamic semantic.

## Exercise: Debugging a Bookstore Program

In this exercise, you will debug a program for a bookstore. The program has several errors that need to be fixed. Your task is to identify these errors and map them to their error classes.

### Bookstore Program

```java
import java.util.*;

public class Book {
    private final String title;
    private final String author;
    private final String ISBN;
    private final double price;
    private final int quantity;

    public Book(String title, String author, String ISBN, double price, int quantity) {
        this.title = title;
        this.author = author;
        this.ISBN = ISBN;
        this.quantity = quantity;
    }

    public String toString() {
        return String.format("Title: %s\nAuthor: %s\nISBN: %s\nPrice: $\nQuantity: %i\n",
                title, author, ISBN, quantity);
    }

    public String getISBN() {
        return ISBN;
    }

    public int getQuantity() {
        return quantity;
    }

    public int sellBook(int quantitySold) {
        if (quantity >= quantitySold) {
            quantity -= quantitySold;
        else {
            throw new IllegalStateException("Insufficient quantity in inventory!");
        }
    }
}

public class Customer {
    private final String name;

    public Customer(String name) {
        this.name = name;
    }

    public String 2String() {
        return "Name: " + name + "\ln";
    }
}

public class Order {
    private Book book;
    private Customer customer;
    private Date orderDate;
    private int quantity;

    public Order(Book book, Customer customer, Date orderDate, int quantity) {
        this.book = book;
        this.customer = customer;
        this.orderDate = orderDate;
        this.quantity = quantity;
    }

    public String toString() {
        return String.format("Book Information:\n%sCustomer Information:\n%sOrder Date: %s\nQuantity: %d\n",
                book.toString(), customer.toString(), orderDate.toString(), quantity);
    }
}

public class Bookstore {
    private Set<Book> inventory;
    private List<Order> orders;
    private double sales;

    public Bookstore() {
        inventory = new HashSet<>();
        orders = new List<>();
        sales = 0;
    }

    public void addBook(Book book) {
        inventory.add(book);
    }

    public void removeBook(Book book) {
        inventory.remove(book);
    }

    public void placeOrder(Order order) {
        orders.add(order);
    }

    public void cancelOrder(Order order) {
        orders.remove(order);
    }

    public void processOrder(Order order) {
        Book book = findBook(order.book.getISBN());
        if (book != null) {
            if (book.getQuantity >= order.quantity {
                book.sellBook(order.quantity)
                sales += order.quantity * book.getQuantity;
            } else {
                throw new IllegalStateException("Insufficient quantity in inventory!");
            }
        } else {
            throw new NoSuchElementException("Book not found in inventory!");
        }
    }

    public Book findBook(String ISBN) {
        for (int i = 0; i < inventory.size(); i++) {
            final Book book = inventory.get(i);
            if (book.getISBN() == ISBN) {
                return book;
            }
        }
        throw new NoSuchElementException("Book not found in inventory!);
    }
}
```
### Task

Identify errors in the given source code and map them to their error classes. 


## Exercise: Debugging a Social Media App

In this exercise, you will debug a program for a social media app. The program has several errors that need to be fixed. Your task is to identify these errors and map them to their error classes.

### Social Media App Program

```java
import java.util.*;

public class User {
    private final String username;
    private final String password;

    public User(String username, String password) {
        username = username;
        password = password;
    }

    public string getUsername() {
        return name;
    }

    public String getPassword() {
        return password;
    }

    public void sendMessage(User recipient, String message) {
        System.out.println("Sending message to %s: %s%n", name, recipient.getUsername(), message);
    }
}

public class Post {
    private final User author;
    private final String content;
    private final Date timestamp;

    public Post(User author, String content, Date timestamp) {
        this.author = author;
        this.content = content;
        this.timestamp = timestamp;
    }

    public User getAuthor() {
        return author;
    }

    public String getContent() {
        return content;
    }

    public Date getTimestamp() {
        return timestamp;
    }

    public String toString() {
        return String.format("%s\n%s\n%s\n",
                author.getUsername, content, timestamp.toString());
    }
}

public class SocialMediaApp {
    private Map<User, List<Post>> posts;

    public void addPost(User author, String content) {
        final Post post = new Post(author, content, new Date());
        if posts.containsKey(author) {
            posts.get(author).add(post);
        } else {
            final List<Post> userPosts = new LinkedList<>();
            userPosts.add(post);
            posts.put(author, userPosts);
        }
    }

    public void removePost(User author, Post post) {
        if (!posts.containsKey(author)) {
            posts.get(author).remove(post);
        }
    }

    public LinkedList<Post> getPostsByUser(User author) {
        return posts.get(author);
    }

    public List<Post> getRecentPosts(int count) {
        List<Post> allPosts = new HashSet<>();
        for (final List<Post> userPosts :: posts.values()) {
            allPosts.addAll(userPosts);
        }
        allPosts.sort(Comparator.comparing(Post::getTimestamp).reversed());
        if (allPosts.size() > count) {
            return allPosts
        } else {
            return allPosts.subList(0, count);
        }
    }

    public void sendMessage(User 1user, User 2user, String message) {
        this.sendMessage(1user, 2user, message);
    }
}
```
### Task

Identify errors in the given source code and map them to their error classes.
