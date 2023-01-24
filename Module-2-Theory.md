# Java Fundamentals
### Declarations and Access Controls
- Java is a [statically typed language.](https://stackoverflow.com/questions/1517582/what-is-the-difference-between-statically-typed-and-dynamically-typed-languages)
- This means that every variable, parameter and return value has a type.
- The type of variable determines the size and layout of the variable's memory; the range of values that can be stored within that memory;
- The compiler will enforce these restrictions, and generate error messages if you violate them.
- Java requires four things to declare a variable in the program :
  - The type of the variable
  - The name of the variable
  - The value of the variable
  - semicolon to terminate the statement
- ```java
  //DataType variableName = value;
  int studentId = 10035;
  ```
  Similarly we can declare other variables classes, interfaces, methods, etc.
### Declare Classes
- Java is an object-oriented language. Everything in java revolves around classes and objects.
- Creating class is like building a skeleton of an Object.
- All the data members and member functions of a class are defined inside a class.
```java
 class Student {
   // class body
}
```
### Declare Interface
- An interface is a collection of [abstract methods](https://www.javatpoint.com/abstract-method-in-java). A class implements an interface, thereby inheriting the abstract methods of the interface.
- An interface is defined by using the interface keyword.
```java
interface Classroom {
  // interface body
}
```
### Declare Class Members
- A class members are the variables and methods defined inside the class.
- A class can have any number of methods and variables.
- A class are useful for organizing the code and implementing OOP Concepts.
-  Generally, there are two types of class members:
  - Data members
  - Member functions
```java
class Student {
  int studentId; //data member
  String studentName; // data member 
  void display() { // member function
    System.out.println("Student Id : " + studentId);
    System.out.println("Student Name : " + studentName);
  }
}
```
### Constructors and Destructors (Deconstructors)
**Constructors**
- A constructor is a special type of method that is used to initialize objects.
- The constructor is called when an object of a class is created.
- It can be used to set initial values for object attributes:
```java
class Student {
  int studentId;
  String studentName;
  Student(int id, String name) { // constructor
    studentId = id; // set studentId
    studentName = name; // set studentName
  }
  void display() {
    System.out.println("Student Id : " + studentId);
    System.out.println("Student Name : " + studentName);
  }
}
```
There are different types of constructors in Java:
- Default constructor (no parameters)
  - A default constructor is a constructor that does not have any parameters.
  - Java compiler automatically create a no-arg constructor during the execution of the program.
  ```java
  class Student {
    int studentId;
      String studentName;
     
  }
  class TestStudent {
    public static void main(String[] args) {
      Student s1 = new Student(); // default constructor called
    }
  }
  ```
- No-arg constructor
  - A no-arg constructor is a constructor that does not have any parameters.
  - We can also create a no-arg constructor explicitly.
  ```java
  class Student {
  int studentId;
  String studentName;
    Student() { // no-arg constructor
    studentId = 1001;
    studentName = "Rishu";
    }
  }
  class TestStudent {
    public static void main(String[] args) {
    Student s1 = new Student(); // default constructor called
    }
  }
  ```
- Parameterized constructor
    - A parameterized constructor is a constructor that has parameters.
    - We can create a parameterized constructor explicitly.
    ```java
    class Student {
      int studentId;
      String studentName;
      Student(int id, String name) { // parameterized constructor
        studentId = id;
        studentName = name;
      }
    }
    ```
- Copy constructor
- A copy constructor is a constructor that creates an object by copying an existing object.
- We can create a copy constructor explicitly.
```java
class Student {
  int studentId;
  String studentName;
  Student(int id, String name) { // parameterized constructor
    studentId = id;
    studentName = name;
  }
  Student(Student s) { // copy constructor
    studentId = s.studentId;
    studentName = s.studentName;
  }
}
```
**Deconstructors/Destructors**
- A destructor is a special type of method that is used to destroy objects.
- The destructor is called when an object of a class is destroyed and free up memory.
```java
class Student {
  int studentId;
  String studentName;
  Student(int id, String name) { // parameterized constructor
    studentId = id;
    studentName = name;
  }
  void display() {
    System.out.println("Student Id : " + studentId);
    System.out.println("Student Name : " + studentName);
  }
  protected void finalize() {
    System.out.println("Object is destroyed");
  }
}
- ```
### Access Modifiers
### Initialization Blocks
### Arrays, Enums
### Naming Conventions
