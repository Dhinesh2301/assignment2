# EXPERIMENT – Student Tuition Management using Abstract Class and Inheritance

## AIM

To create an abstract class named `Student` for Parker University and implement subclasses `UndergraduateStudent`, `GraduateStudent`, and `StudentAtLarge` with different tuition fee calculations using inheritance and method overriding in Java.

---

# ALGORITHM

1. Start the program.
2. Create an abstract class named `Student`.
3. Declare fields for student ID, last name, and annual tuition.
4. Create a constructor to initialize student ID and last name.
5. Create getter and setter methods for all fields.
6. Declare an abstract method named `setTuition()`.
7. Create a subclass named `UndergraduateStudent` and override the `setTuition()` method to assign tuition as `$4000`.
8. Create a subclass named `GraduateStudent` and override the `setTuition()` method to assign tuition as `$6000`.
9. Create a subclass named `StudentAtLarge` and override the `setTuition()` method to assign tuition as `$2000`.
10. Create a `StudentDemo` class.
11. Create an array of student objects.
12. Store objects of all three student types in the array.
13. Display the student details and tuition fees.
14. Stop the program.

---

# PROGRAM

## Student.java

```java id="7m2e5w"
public abstract class Student {

    private int studentId;
    private String lastName;
    protected double annualTuition;

    // Constructor
    public Student(int studentId, String lastName) {
        this.studentId = studentId;
        this.lastName = lastName;
    }

    // Getter for studentId
    public int getStudentId() {
        return studentId;
    }

    // Setter for studentId
    public void setStudentId(int studentId) {
        this.studentId = studentId;
    }

    // Getter for lastName
    public String getLastName() {
        return lastName;
    }

    // Setter for lastName
    public void setLastName(String lastName) {
        this.lastName = lastName;
    }

    // Getter for annualTuition
    public double getAnnualTuition() {
        return annualTuition;
    }

    // Abstract method
    public abstract void setTuition();

    // Display method
    public void display() {
        System.out.println("Student ID : " + studentId);
        System.out.println("Last Name  : " + lastName);
        System.out.println("Tuition Fee: $" + annualTuition);
        System.out.println();
    }
}
```

---

## UndergraduateStudent.java

```java id="n5z8uy"
public class UndergraduateStudent extends Student {

    public UndergraduateStudent(int studentId, String lastName) {
        super(studentId, lastName);
        setTuition();
    }

    @Override
    public void setTuition() {
        annualTuition = 4000;
    }
}
```

---

## GraduateStudent.java

```java id="s6f9tx"
public class GraduateStudent extends Student {

    public GraduateStudent(int studentId, String lastName) {
        super(studentId, lastName);
        setTuition();
    }

    @Override
    public void setTuition() {
        annualTuition = 6000;
    }
}
```

---

## StudentAtLarge.java

```java id="4g1ywr"
public class StudentAtLarge extends Student {

    public StudentAtLarge(int studentId, String lastName) {
        super(studentId, lastName);
        setTuition();
    }

    @Override
    public void setTuition() {
        annualTuition = 2000;
    }
}
```

---

## StudentDemo.java

```java id="8j3mqp"
public class StudentDemo {

    public static void main(String[] args) {

        Student[] students = new Student[6];

        students[0] = new UndergraduateStudent(101, "Arun");
        students[1] = new UndergraduateStudent(102, "Kumar");

        students[2] = new GraduateStudent(201, "Ravi");
        students[3] = new GraduateStudent(202, "Priya");

        students[4] = new StudentAtLarge(301, "Suresh");
        students[5] = new StudentAtLarge(302, "Divya");

        // Display details
        for (Student s : students) {
            s.display();
        }
    }
}
```

---

# OUTPUT

<img width="638" height="783" alt="image" src="https://github.com/user-attachments/assets/c760338d-7bcc-4cc5-9740-ad571953ba0a" />


# RESULT

Thus the abstract class `Student` and its subclasses `UndergraduateStudent`, `GraduateStudent`, and `StudentAtLarge` were created successfully and the tuition fees were calculated using inheritance and method overriding in Java.
