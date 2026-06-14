# 📚 LibFlow-Pro

A console-based **Library Management System** built with Java. Manage books, members, and transactions through a simple interactive menu.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📖 Add Book | Register new books with ID, title, and author |
| 👤 Add Member | Register library members |
| 📤 Issue Book | Lend a book to a member |
| 📥 Return Book | Accept a returned book |
| 📋 List Books | View all books and their availability |
| 👥 List Members | View all registered members |

---

## 🛠️ Tech Stack

- **Language:** Java
- **Concepts:** OOP (Classes, Encapsulation, Constructors)
- **Data Structure:** `ArrayList`
- **Interface:** Console / Menu-driven

---

## 📂 Project Structure

```
LibFlow-Pro/
└── LibraryManagementSystem.java
    ├── Book          → Stores book details & issue status
    ├── Member        → Stores member info
    ├── Library       → Core logic (add, issue, return, list)
    └── main()        → Entry point with menu loop
```

---

## ⚙️ Getting Started

### Prerequisites
- Java JDK 8 or higher

### Compile
```bash
javac LibraryManagementSystem.java
```

### Run
```bash
java LibraryManagementSystem
```

---

## 🖥️ Menu Preview

```
===== LIBRARY MANAGEMENT SYSTEM =====
1. Add Book
2. Add Member
3. Issue Book
4. Return Book
5. List Books
6. List Members
7. Exit
Enter your choice:
```

---

## 🔮 Planned Enhancements

- [ ] Search books by title or author
- [ ] Delete books / remove members
- [ ] Fine calculation for late returns
- [ ] File-based data persistence
- [ ] MySQL database integration
- [ ] GUI with Java Swing or JavaFX
- [ ] Web version with Spring Boot + React

---

## 👨‍💻 Author

**Rishu Rajan**  
GitHub: [@rishu072](https://github.com/rishu072)
