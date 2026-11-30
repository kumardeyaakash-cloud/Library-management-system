# 📚 Smart University Library Management System

A console-based **Library Management System developed in C** for managing books, library members, borrowing, returns, renewals, fines, ratings, waitlists, and librarian operations.

The project demonstrates practical use of **structures, functions, file handling, arrays, strings, loops, conditional statements, and time/date handling in C**.

---

## 📌 Project Overview

The **Smart University Library Management System** is designed to simplify the basic operations of a university library.

The system provides separate facilities for:

- Public users
- Students
- Faculty members
- Librarians / Administrators

It maintains information about books, registered members, and borrowing records using binary files.

---

## ✨ Main Features

### 📖 Book Management

- Browse the complete library catalog
- Search books by:
  - Title
  - Author
  - Category
  - ISBN
- View book availability
- View shelf location
- View book ratings
- View trending and most borrowed books
- Add new books
- Restock existing books

### 👤 Member Management

Users can register as:

- **Student**
- **Faculty Member**

Each registered member receives:

- Unique Member ID
- 4-digit PIN
- Personal library account
- Borrowing history
- Fine information

### 🎓 Student Borrowing Rules

- Maximum books: **3**
- Loan period: **14 days**

### 👨‍🏫 Faculty Borrowing Rules

- Maximum books: **6**
- Loan period: **30 days**

### 🔄 Borrowing & Return System

Members can:

- Borrow available books
- Return borrowed books
- View current loans
- View previous loan history
- Renew a book for **7 additional days**
- Renew each loan a maximum of **one time**

A book cannot be renewed if another member is waiting for it or if the book is already overdue.

### ⏳ Book Waitlist

If all copies of a book are currently issued, a member can join its waiting list.

The system maintains a queue with a maximum of **10 members per book**.

When the book becomes available, priority is given to the member at the front of the waitlist.

### 💰 Fine Management

The system automatically calculates overdue fines.

**Fine Rate: ₹5 per overdue day**

Members with pending fines must clear them before borrowing another book.

The system also maintains:

- Pending fine amount
- Total fines paid

### ⭐ Book Rating

When returning a book, members can give it a rating from:

**1 to 5 stars**

The ratings are stored and used to calculate the average rating of each book.

### 🔥 Trending Books

The system tracks how many times each book has been borrowed.

The **Top Trending Books** feature displays the most frequently borrowed books along with their ratings.

---

## 👨‍💼 Librarian Admin Console

The project contains a separate librarian control panel.

### Default Librarian Passcode

```text
8888
```

The librarian can:

1. View the complete book catalog
2. Add a new book
3. Rest
