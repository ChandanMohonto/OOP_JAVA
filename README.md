

````markdown
# Java Programming Questions and Answers

## **Set-A:**
1. **What are classes and objects? Explain them.**
   
   - **Class:**
     A **class** is a blueprint or template for creating objects. It defines properties (fields) and behaviors (methods) that the objects created from it will have.
     
     Example:
     ```java
     class Car {
         String brand; // property
         int year;     // property
         
         void start() { // behavior
             System.out.println("Car started");
         }
     }
     ```
     In this example, the class `Car` has two properties (`brand`, `year`) and one method (`start`).

   - **Object:**
     An **object** is an instance of a class. When a class is defined, no memory is allocated. Memory is allocated only when an object is created. An object can access the properties and methods defined in its class.
     
     Example:
     ```java
     public class Main {
         public static void main(String[] args) {
             Car myCar = new Car();  // Creating an object of the class Car
             myCar.start();           // Calling the method of the object
         }
     }
     ```

2. **Find the output. If you need to modify anything, do it.**
   
   **Code Provided:**
   ```java
   public class Mid {
       byte a = 168, b = 125;

       Mid() {
           System.out.println(a + b);
       }

       public static void main(String[] args) {
           Mid ob = new Mid();  // Calls the constructor
       }
   }
````

**Explanation:**

* `a` and `b` are byte variables. The constructor `Mid()` adds them together and prints the result.
* The output will be: `293`, as `168 + 125 = 293`.

**Output:**

```
293
```

---

## **Set-C:**

1. **What is a Constructor in Java and why is it important?**

   A **constructor** is a special type of method in Java that is called when an object is instantiated. It has the same name as the class and does not return any value. Constructors are used to initialize objects and set default values for their properties.

   **Importance:**

   * Constructors allow setting initial values for object fields.
   * They help ensure that the object is in a valid state when created.

   **Example:**

   ```java
   class Car {
       String brand;
       int year;

       // Constructor
       Car(String brand, int year) {
           this.brand = brand;
           this.year = year;
       }

       void display() {
           System.out.println("Brand: " + brand + ", Year: " + year);
       }
   }

   public class Main {
       public static void main(String[] args) {
           Car myCar = new Car("Toyota", 2020);
           myCar.display();  // Brand: Toyota, Year: 2020
       }
   }
   ```

2. **Write a Java program to multiply three integer numbers using a static method.**

   **Code:**

   ```java
   class Multiply {
       static int multiply(int a, int b, int c) {
           return a * b * c;
       }

       public static void main(String[] args) {
           int result = multiply(2, 3, 4);
           System.out.println("Product: " + result);  // Output: 24
       }
   }
   ```

---

## **Set-D:**

1. **What is method overloading? How does it work in Java? How many types of overloading are used in Java?**

   * **Method Overloading** is a concept in Java where multiple methods have the same name but different parameters (either different type or number of parameters). The method that is called depends on the number or type of arguments passed during the function call.

   * **How It Works:**
     Java identifies which overloaded method to call based on the number and type of arguments passed during the method call.

   * **Example:**

     ```java
     class Calculator {
         // Method to add two integers
         int add(int a, int b) {
             return a + b;
         }

         // Method to add three integers (overloaded method)
         int add(int a, int b, int c) {
             return a + b + c;
         }
     }

     public class Main {
         public static void main(String[] args) {
             Calculator calc = new Calculator();
             System.out.println(calc.add(2, 3));         // Calls the first method (5)
             System.out.println(calc.add(2, 3, 4));      // Calls the second method (9)
         }
     }
     ```

   * **Types of Overloading in Java:**

     1. **Method Overloading by Number of Parameters:**

        * Two methods with the same name but different numbers of parameters.
     2. **Method Overloading by Type of Parameters:**

        * Two methods with the same name but different types of parameters.
2. **What will be the output here? Explain (if you need to modify anything, do it).**

   **Code Provided:**

   ```java
   public class B1 {
       int a = 8, b = 56;

       int B1(int a, int b) {
           a = a;
           b = b;
           System.out.println(a + b);
       }

       void Display() {
           System.out.println(a + b);
       }

       public static void main(String[] args) {
           B1 ob = new B1();
           ob.Display();
       }
   }
   ```

   **Explanation:**

   * The constructor is incorrectly named `B1` instead of matching the class name `B1`.
   * Constructors cannot return values, so the constructor should not have a return type (`int`).
   * The `Display` method correctly prints the sum of `a` and `b`.

   **Corrected Code:**

   ```java
   public class B1 {
       int a = 8, b = 56;

       // Correct constructor
       B1() {
           System.out.println(a + b);  // Prints sum of a and b
       }

       void Display() {
           System.out.println(a + b);  // Prints sum of a and b
       }

       public static void main(String[] args) {
           B1 ob = new B1();  // Calls constructor, prints 64
           ob.Display();  // Calls Display method, prints 64
       }
   }
   ```

   **Output:**

   ```
   64
   64
   ```

---

## **Set-F:**

1. **Difference between default constructor and parameterized constructor. Explain when they are invoked and how they are defined in a class.**

   * **Default Constructor:**

     * A **default constructor** takes no parameters and is automatically provided by Java if no constructor is defined in the class. It initializes the object’s fields with default values.

     **Example:**

     ```java
     class Car {
         String brand;
         int year;

         Car() {  // Default constructor
             brand = "Toyota";
             year = 2020;
         }
     }
     ```

   * **Parameterized Constructor:**

     * A **parameterized constructor** takes arguments and allows passing specific values to initialize an object’s fields when it is created.

     **Example:**

     ```java
     class Car {
         String brand;
         int year;

         Car(String brand, int year) {  // Parameterized constructor
             this.brand = brand;
             this.year = year;
         }
     }
     ```

   **When they are invoked:**

   * Default constructor is invoked when no arguments are passed during object creation.
   * Parameterized constructor is invoked when specific values are passed during object creation.

2. **Code related:**

   * Find the output and explain. Modify if necessary.

   **Code:**

   ```java
   public class Test {
       void add(int a, int b) {
           System.out.println(a + b);  // Directly print the sum
       }

       void add(int a, int b, int c) {
           System.out.println(a + b + c);  // Directly print the sum
       }

       public static void main(String[] args) {
           Test Test = new Test();
           Test.add(12, 13);  // Output: 25
           Test.add(3, 4, 5);  // Output: 12
       }
   }
   ```

   **Output:**

   ```
   25
   12
   ```

---

## **Set-G:**

1. **Purpose of this keyword. Write down the specific use of this keyword.**

   The `this` keyword is used to refer to the current object instance. It can be used to distinguish between instance variables and local variables when they have the same name.

   **Example:**

   ```java
   class Person {
       String name;

       Person(String name) {
           this.name = name;  // 'this.name' refers to the instance variable
       }

       void display() {
           System.out.println("Name: " + this.name);
       }
   }

   public class Main {
       public static void main(String[] args) {
           Person p = new Person("John");
           p.display();  // Output: Name: John
       }
   }
   ```

2. **Find the output of the following code. If needed, modify anything.**

   **Code:**

   ```java
   class Test {
       int x = 5;

       void display() {
           System.out.println(x);  // Output: 5
       }

       public static void main(String[] args) {
           Test obj = new Test();
           obj.display();
       }
   }
   ```

   **Output:**

   ```
   5
   ```

---

## **Set-H:**

1. **Write down the rules and considerations of method overloading. Determine the factors that cause two methods to be considered overloaded.**

   **Rules of Method Overloading:**

   * Methods must have the same name.
   * The number or type of parameters must differ.
   * Return type does not matter in method overloading.

   **Example of Overloading:**

   ```java
   class Calculator {
       int add(int a, int b) {
           return a + b;
       }

       int add(int a, int b, int c) {
           return a + b + c;
       }
   }
   ```

2. **Write a Java program to find the average of two numbers using a parameterized constructor.**

   **Code:**

   ```java
   class Average {
       double num1, num2;

       // Parameterized constructor
       Average(double num1, double num2) {
           this.num1 = num1;
           this.num2 = num2;
       }

       void calculateAverage() {
           double average = (num1 + num2) / 2;
           System.out.println("Average: " + average);
       }
   }

   public class Main {
       public static void main(String[] args) {
           Average avg = new Average(10.5, 20.5);
           avg.calculateAverage();  // Output: Average: 15.5
       }
   }
   ```

---

