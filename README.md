# Modular Calculator System (Task 4)

This project is a modular, console-based calculator designed to demonstrate core Java method concepts. Unlike a simple script, this application uses a structured architecture with separate methods for input, logic, and display, adhering to the "Separation of Concerns" principle.

## 🚀 Features Implemented

### 1. Method Overloading
* **Concept:** Defining multiple methods with the same name but different parameters.
* **Implementation:** I created two `add` methods—one for `int` and one for `double`—allowing the system to handle different data types flexibly without needing unique names like `addInt` or `addDouble`.

### 2. Pass-by-Value Demonstration
* **Concept:** In Java, when we pass a primitive variable to a method, we are passing a *copy* of the value, not the original variable itself.
* **Implementation:** The `demonstratePassByValue()` method proves this by modifying a variable inside a method and showing that the original variable in `main` remains unchanged.

### 3. Exception Handling
* **Concept:** Preventing crashes when illegal mathematical operations occur.
* **Implementation:** The `divide` method checks if the denominator is `0`. If it is, it throws a controlled `ArithmeticException`, which is caught by the main loop to display a friendly error message instead of crashing the program.

### 4. Modular Architecture
* **Utility Methods:** Reusable blocks like `printMenu()` and `getIntInput()` reduce code redundancy.
* **Return Values:** Methods return data to the caller rather than printing it directly, making the logic reusable in different contexts.

---

## 🧪 Sample Test Cases (Execution Log)

Here is the output from my local testing, verifying all requirements.

### Test Case 1: Standard Calculation
```text
=== MODULAR CALCULATOR SYSTEM ===

1. Add (+)
2. Subtract (-)
3. Multiply (*)
4. Divide (/)
5. Demo Pass-by-Value
6. Exit
Select operation: 3
Enter first number: 12
Enter second number: 4
Result: 12.00 * 4.00 = 48.00