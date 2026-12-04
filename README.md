# Electricity Bill Management System

## 1. Project Title

**Electricity Bill Management System**

A Java console application that calculates electricity charges for domestic and commercial customers according to the number of units consumed.

## 2. Project Objectives

The main objectives of this project are:

- To calculate an electricity bill based on the units consumed by a customer.
- To apply different billing rates for domestic and commercial connections.
- To use a common interface for the bill-calculation method.
- To demonstrate object-oriented programming concepts in Java.
- To make the billing calculation organized by keeping the logic for each customer category in a separate class.

## 3. Technologies Used

| Technology / Concept | Purpose |
|---|---|
| Java | Main programming language |
| JDK | Compiling and running the Java program |
| Visual Studio Code | Writing and editing the source code |
| `Scanner` class | Accepting input from the user |
| Interface | Providing a common bill-calculation method |
| Classes and methods | Separating domestic and commercial billing logic |
| `if`, `else if`, `else` | Applying the electricity-unit slabs |

## 4. Implementation Details

The visible source code is organized into an interface and three classes.

### A. `ElectricityBills` interface

The interface provides the common bill-calculation method used by the customer-category classes. The visible implementations use this method:

```java
public double CalculateBill(int units)
```

### B. `Domestic` class

The `Domestic` class implements `ElectricityBills` and calculates the bill for a domestic connection.

The visible calculation for consumption above 200 units is:

```java
bill = (100 * 2) + (100 * 3) + (units - 200) * 5;
```

This calculation charges:
- First 100 units at 2 per unit.
- Next 100 units at 3 per unit.
- Units above 200 at 5 per unit.

### C. `Commercial` class

The `Commercial` class also implements `ElectricityBills`. It calculates the bill for a commercial connection using conditional statements.

The visible code applies these rates:

| Units consumed | Calculation |
|---|---|
| Up to 100 | `units * 5` |
| 101 to 200 | `(100 * 5) + (units - 100) * 7` |
| Above 200 | `(100 * 5) + (100 * 7) + (units - 200) * 10` |

### D. `Bill` class

The screenshot shows `Bill` as the public class containing the `main()` method. It creates a `Scanner` object to read input from the keyboard and begins asking the user for customer details.

The complete input and output statements are not fully visible in the supplied screenshot.

## 5. Program Flow

1. Start the Java application.
2. Read the customer details and electricity units entered by the user.
3. Identify the customer category (domestic or commercial).
4. Call the corresponding `CalculateBill(int units)` method.
5. Calculate the bill using the applicable unit slabs.
6. Return the calculated bill.

## 6. How to Compile and Run

If all the classes are saved in one source file named `Bill.java`, open a terminal in the project folder and run:

```bash
javac Bill.java
java Bill
```

Make sure the Java Development Kit (JDK) is installed.

## 7. Java Concepts Demonstrated

- **Interface:** Defines a common method for bill calculation.
- **Classes:** `Domestic`, `Commercial`, and `Bill` organize the program.
- **Implementation:** The `Domestic` and `Commercial` classes implement the `ElectricityBills` interface.
- **Method overriding:** Both customer-category classes provide their own implementation of `CalculateBill(int units)`.
- **Conditional statements:** `if`, `else if`, and `else` select the applicable billing slab.
- **User input:** `Scanner` reads information entered through the console.

## 8. Conclusion

The Electricity Bill Management System demonstrates how Java can be used to calculate electricity charges for different customer categories. It uses an interface, separate classes, methods, and conditional statements to keep the billing logic organized.

---

**Source note:** This README is based on the code visible in the supplied screenshot. The domestic calculation for 200 units or less, the complete `ElectricityBills` interface, and the rest of the `Bill` class are not fully visible. Confirm those details against the complete source code before submission.
