[Employees.java](https://github.com/user-attachments/files/35512689/Employees.java)[Students.java](https://github.com/user-attachments/files/35512431/Students.java)# Oops-Assignment
[Uploading Students.java…]()
package com.java.basics;

public class Students {
	String name;
    int age;

    Students(String n) {
        name = n;
    }

    Students(String n, int a) {
        name = n;
        age = a;
    }

    void display() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
    }

    public static void main(String[] args) {

        Students s1 = new Students("Aruna");
        Students s2 = new Students("Bharathi", 24);

        s1.display();
        s2.display();
    }
}

[Uploading Employees.java…]()

package com.java.basics;
class Calculator {
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
}

// Part B: Method Overriding (Employee Bonus)
class EmployeeBonus {
    double calculateBonus(double salary) {
        return salary * 0.05; // 5% base bonus
    }
}

class FullTimeEmployee extends EmployeeBonus {
    @Override
    double calculateBonus(double salary) {
        return salary * 0.15; // 15% bonus for full-time
    }
}

class ContractEmployee extends EmployeeBonus {
    @Override
    double calculateBonus(double salary) {
        return salary * 0.08; // 8% bonus for contract
    }
}

public class Employees {
    public static void main(String[] args) {
        // Method Overloading demo
        Calculator calc = new Calculator();
        System.out.println("Integer sum: " + calc.add(10, 20));
        System.out.println("Decimal sum: " + calc.add(12.5, 7.5));

        // Method Overriding demo
        EmployeeBonus emp1 = new FullTimeEmployee();
        EmployeeBonus emp2 = new ContractEmployee();
        System.out.println("Full-time bonus: " + emp1.calculateBonus(50000));
        System.out.println("Contract bonus: " + emp2.calculateBonus(50000));
    }
}

#banking Application
[BankingApplication.java](https://github.com/user-attachments/files/35512724/BankingApplication.java)[PaymentSystem.java](https://github.com/user-attachments/files/35512920/PaymentSystem.java)



package com.java.basics;

public class BankingApplication {
	 private String name;
	    private double balance;

	    public void setName(String n) {
	        name = n;
	    }

	    public String getName() {
	        return name;
	    }

	    public void setBalance(double b) {
	        if (b >= 0) {
	            balance = b;
	        }
	    }

	    public double getBalance() {
	        return balance;
	    }

	    void withdraw(double amount) {

	        if (amount <= balance) {
	            balance = balance - amount;
	            System.out.println("Withdrawal successful");
	        }
	        else {
	            System.out.println("Insufficient balance");
	        }
	    }

	    public static void main(String[] args) {

	        BankingApplication b = new BankingApplication();

	        b.setName("Aruna");
	        b.setBalance(10000);

	        System.out.println("Name: " + b.getName());

	        b.withdraw(2000);

	        System.out.println("Balance: " + b.getBalance());
	    }
}


[EmployeeTypes.java](https://github.com/user-attachments/files/35512769/EmployeeTypes.java)
package com.java.basics;

class CompanyEmployee {
    String name;
    int id;

    CompanyEmployee(String name, int id) {
        this.name = name;
        this.id = id;
    }

    void displayResponsibilities() {
        System.out.println("Employee (" + name + ", ID: " + id + "): Performs general organizational duties.");
    }
}

class Developer extends CompanyEmployee {
    Developer(String name, int id) {
        super(name, id);
    }

    @Override
    void displayResponsibilities() {
        System.out.println("Developer (" + name + ", ID: " + id + "): Writes, tests, and maintains application code.");
    }
}

class Manager extends CompanyEmployee {
    Manager(String name, int id) {
        super(name, id);
    }

    @Override
    void displayResponsibilities() {
        System.out.println("Manager (" + name + ", ID: " + id + "): Plans sprints, allocates tasks, and guides the team.");
    }
}

public class EmployeeTypes {
    public static void main(String[] args) {
        CompanyEmployee dev = new Developer("Karthik", 101);
        CompanyEmployee mgr = new Manager("Meena", 102);

        dev.displayResponsibilities();
        mgr.displayResponsibilities();
    }
}

[PaymentSystem.java](https://github.com/user-attachments/files/35512930/PaymentSystem.java)
package com.java.basics;

	abstract class Payment {
	    double amount;

	    Payment(double amount) {
	        this.amount = amount;
	    }

	    abstract void processPayment();
	}

	class UPIPayment extends Payment {
	    private String upiId;

	    UPIPayment(double amount, String upiId) {
	        super(amount);
	        this.upiId = upiId;
	    }

	    @Override
	    void processPayment() {
	        System.out.println("Processing UPI payment of Rs." + amount + " via UPI ID: " + upiId);
	    }
	}

	class CreditCardPayment extends Payment {
	    private String cardLast4Digits;

	    CreditCardPayment(double amount, String cardLast4Digits) {
	        super(amount);
	        this.cardLast4Digits = cardLast4Digits;
	    }

	    @Override
	    void processPayment() {
	        System.out.println("Processing Credit Card payment of Rs." + amount + " using card ending in " + cardLast4Digits);
	    }
	}

	public class PaymentSystem {
	    public static void main(String[] args) {
	     
	        Payment payment;

	        payment = new UPIPayment(750.0, "aruna@okicici");
	        payment.processPayment();

	        payment = new CreditCardPayment(2400.0, "4829");
	        payment.processPayment();
	    }
	}

