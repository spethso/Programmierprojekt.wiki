# Excercise Sheet: Structure of Java programs

In this exercise sheet, you will learn to read and understand the structure of simple Java programs.

## Exercise: Working with a Bank Account

You have been given a program that models a bank account.

### Program and Example

```java
public class BankAccount {
    private final String ownerName;
    private final int accountNumber;
    private double balance;

    public BankAccount(final String ownerName, final int accountNumber, final double balance) {
        this.ownerName = ownerName;
        this.accountNumber = accountNumber;
        this.balance = balance;
    }

    public void deposit(final double amount) {
        if (amount < 0) {
            System.out.println("Amount must be positive.");
        }
        balance += amount;
    }

    public void withdraw(final double amount) {
        if (amount < 0) {
            System.out.println("Amount must be positive.");
        } else if (balance < amount) {
            System.out.println("Insufficient funds.");
        } else {
            balance -= amount;
        }
    }

    public double getBalance() {
        return balance;
    }
}

public class BankDemo {
    public static void main(String[] args) {
        final BankAccount account = new BankAccount("John Doe", 12345, 1000.0);
        account.deposit(500.0);
        account.withdraw(200.0);
        final double balance = account.getBalance();
        System.out.println("Current balance: " + balance);
    }
}
```

### Tasks

1. Discuss for each line the components this source code consists of.
Pay attention to the correct technical terms, such as _instruction_, _expression_, _keyword_, _token_, _parameter_, _argument_, etc. 
2. Discuss which parts an operation signature consists of.
3. Explain for `final BankAccount account = new BankAccount("John Doe", 12345, 1000.0);` the terms "declaration", "initialisation", "allocation", and "assignment".
Also consider how objects and primitive datatypes are stored in Java.



**Next Sheet**: [_Foundation of object usage_](Exercise-Sheet-4)