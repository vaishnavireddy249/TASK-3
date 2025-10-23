# 📘 Library Management System (Java Project)

## 🧩 Project Overview
This **Library Management System** is a simple **Java console-based mini project** that helps manage books and users in a library.  
It allows users to **view all books, issue a book, and return a book**, demonstrating **Object-Oriented Programming (OOP)** concepts like classes, objects, encapsulation, and methods.

---

## 🛠️ Tools & Technologies Used
- **Language:** Java  
- **IDE:** Visual Studio Code  
- **Execution:** Terminal  
- **Concepts Used:**  
  - Classes & Objects  
  - Encapsulation  
  - Lists (ArrayList)  
  - Conditional Logic & Loops  

---

## 🧱 Classes Overview

| Class Name | Responsibility |
|-------------|----------------|
| **Book** | Represents a book with ID, title, author, and issue status |
| **User** | Represents a library user (ID and name) |
| **Library** | Manages the collection of books and provides methods for issuing/returning |
| **LibraryManagementSystem** | Contains the `main()` method and provides the menu-driven interface |

---

## ⚙️ How to Run the Project

### 1️⃣ Setup
1. Open **VS Code**
2. Create a new file named **`LibraryManagementSystem.java`**
3. Copy and paste the entire project code into it.

### 2️⃣ Compile
Open VS Code **Terminal** and type:
```bash
javac LibraryManagementSystem.java

### 3️⃣ Run
java LibraryManagementSystem

### 💻 Sample Output

===== 📖 LIBRARY MANAGEMENT SYSTEM =====
1. Show all books
2. Issue a book
3. Return a book
4. Exit
Enter your choice: 1

📚 List of Books:
1. Java Programming by James Gosling (Available)
2. Data Structures by Robert Lafore (Available)
3. Operating Systems by Abraham Silberschatz (Available)

Enter your choice: 2
Enter Book ID to issue: 2
✅ Vaishnavi issued the book: Data Structures

Enter your choice: 3
Enter Book ID to return: 2
✅ Vaishnavi returned the book: Data Structures

👋 Exiting Library System. Goodbye!


