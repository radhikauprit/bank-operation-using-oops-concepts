# bank-operation-using-oops-concepts
class based java program with transactions

import java.util.ArrayList;
import java.util.Scanner;

// Represents a bank account
class BankAccount {
    private String accountHolder;
    private int accountNumber;
    private double balance;

    BankAccount(String accountHolder, int accountNumber, double balance) {
        this.accountHolder = accountHolder;
        this.accountNumber = accountNumber;
        this.balance = balance;
    }

    public int getAccountNumber() {
        return accountNumber;
    }

    public String getAccountHolder() {
        return accountHolder;
    }

    public double getBalance() {
        return balance;
    }

    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            System.out.println("Deposit successful! New Balance: " + balance);
        } else {
            System.out.println("Deposit amount must be greater than zero.");
        }
    }

    public void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            System.out.println("Withdrawal successful! New Balance: " + balance);
        } else {
            System.out.println("Insufficient balance or invalid amount.");
        }
    }

    public void displayAccountDetails() {
        System.out.println("Account Holder: " + accountHolder +
                " | Account Number: " + accountNumber +
                " | Balance: " + balance);
    }
}

// Represents a bank that manages multiple accounts
class Bank {
    private ArrayList<BankAccount> accounts = new ArrayList<>();
    private Scanner sc = new Scanner(System.in);

    public void start() {
        int choice;
        do {
            System.out.println("\n=== BANK MANAGEMENT SYSTEM ===");
            System.out.println("1. Create Account");
            System.out.println("2. View All Accounts");
            System.out.println("3. Deposit");
            System.out.println("4. Withdraw");
            System.out.println("5. Check Balance");
            System.out.println("6. Exit");
            System.out.print("Enter choice: ");
            choice = sc.nextInt();

            switch (choice) {
                case 1: createAccount(); break;
                case 2: viewAccounts(); break;
                case 3: depositToAccount(); break;
                case 4: withdrawFromAccount(); break;
                case 5: checkBalance(); break;
                case 6: System.out.println("Thank you for using the bank system."); break;
                default: System.out.println("Invalid choice. Try again.");
            }
        } while (choice != 6);
    }

    private void createAccount() {
        System.out.print("Enter account holder name: ");
        sc.nextLine(); // consume newline
        String name = sc.nextLine();

        System.out.print("Enter account number: ");
        int accNum = sc.nextInt();

        // Check for duplicate account number
        for (BankAccount acc : accounts) {
            if (acc.getAccountNumber() == accNum) {
                System.out.println("Account with this number already exists.");
                return;
            }
        }

        System.out.print("Enter initial deposit: ");
        double balance = sc.nextDouble();

        accounts.add(new BankAccount(name, accNum, balance));
        System.out.println("Account created successfully!");
    }

    private void viewAccounts() {
        if (accounts.isEmpty()) {
            System.out.println("No accounts found.");
            return;
        }
        System.out.println("\n--- All Bank Accounts ---");
        for (BankAccount acc : accounts) {
            acc.displayAccountDetails();
        }
    }

    private void depositToAccount() {
        BankAccount account = findAccount();
        if (account != null) {
            System.out.print("Enter deposit amount: ");
            double amount = sc.nextDouble();
            account.deposit(amount);
        }
    }

    private void withdrawFromAccount() {
        BankAccount account = findAccount();
        if (account != null) {
            System.out.print("Enter withdrawal amount: ");
            double amount = sc.nextDouble();
            account.withdraw(amount);
        }
    }

    private void checkBalance() {
        BankAccount account = findAccount();
        if (account != null) {
            System.out.println("Current Balance: " + account.getBalance());
        }
    }

    private BankAccount findAccount() {
        System.out.print("Enter account number: ");
        int accNum = sc.nextInt();

        for (BankAccount acc : accounts) {
            if (acc.getAccountNumber() == accNum) {
                return acc;
            }
        }
        System.out.println("Account not found.");
        return null;
    }
}

// Main class to run the program
public class BankSystem {
    public static void main(String[] args) {
        new Bank().start();
    }
}
