Student Database Management System (Java + MySQL)

 Overview
This is a simple **Student Database Management System** implemented in **Java** using **JDBC** to connect with a MySQL database.  
It supports basic CRUD (Create, Read, Update, Delete) operations for managing student records.

---

 Project Structure
- **StudentMain.java** → Contains the main menu-driven program to interact with users.  
- **Student.java** → Model class (POJO) representing a student entity.  
- **StudentDAO.java** → Data Access Object (DAO) class for database operations.  
- **DBConnection.java** → Handles database connection using JDBC.

---

 Features
1. Insert new student record  
2. View all student records  
3. Update student department  
4. Delete student record  
5. Exit application  

---

 Database Setup
1. Create a MySQL database named `studentdb`.  
2. Create a table `students` with the following structure:

```sql
CREATE DATABASE studentdb;

USE studentdb;

CREATE TABLE students (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    department VARCHAR(100)
);
```

---

 Database Configuration
Edit the database credentials inside **DBConnection.java**:

```java
private static final String URL = "jdbc:mysql://localhost:3306/studentdb";
private static final String USER = "root";       // Your MySQL username
private static final String PASSWORD = "12345"; // Your MySQL password
```

---

 How to Run
1. Compile all Java files:

```sh
javac StudentMain.java Student.java StudentDAO.java DBConnection.java
```

2. Run the program:

```sh
java StudentMain
```

3. Follow the on-screen menu to perform operations.

---

 Example Menu
```
--- Student Database Menu ---
1. Insert Student
2. View All Students
3. Update Student Department
4. Delete Student
5. Exit
Enter choice: 
```

---

 Requirements
- Java JDK 8 or above  
- MySQL Server  
- MySQL JDBC Driver (`mysql-connector-java-x.x.x.jar`) added to classpath  

---

 Author
Developed as a simple Java-MySQL CRUD project for learning JDBC and database operations.
