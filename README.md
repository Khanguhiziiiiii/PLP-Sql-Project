# 📚 Library Management System Database

## Overview
This project implements a **relational database** for a Library Management System using **MySQL**.  
The database is designed to manage library operations, including tracking members, books, loans, librarians, and book categories.

---

## Features
- **Members Management**: Stores information about library members including name, email, phone, and join date.
- **Books Management**: Keeps track of all books with details such as title, author, ISBN, publication year, and available copies.
- **Librarians**: Manages librarian information for administrative purposes.
- **Loans Tracking**: Tracks which books are borrowed by which members, loan dates, return dates, and status (Borrowed, Returned, Overdue).
- **Book Categories**: Allows organizing books into categories, supporting many-to-many relationships between books and categories.

---

## Database Schema

### Tables and Relationships
1. **Members**
   - `MemberID` (Primary Key)
   - `FirstName`, `LastName`, `Email`, `Phone`, `JoinDate`

2. **Books**
   - `BookID` (Primary Key)
   - `Title`, `Author`, `ISBN`, `PublishedYear`, `CopiesAvailable`

3. **Librarians**
   - `LibrarianID` (Primary Key)
   - `FirstName`, `LastName`, `Email`

4. **Loans**
   - `LoanID` (Primary Key)
   - `MemberID` (Foreign Key → Members)
   - `BookID` (Foreign Key → Books)
   - `LoanDate`, `ReturnDate`, `Status` (ENUM)

5. **BookCategories**
   - `CategoryID` (Primary Key)
   - `CategoryName` (Unique)

6. **Book_Category_Link**
   - `BookID` (Foreign Key → Books)
   - `CategoryID` (Foreign Key → BookCategories)
   - Composite Primary Key (`BookID`, `CategoryID`)

### Relationships
- **One-to-Many**:
  - Members → Loans (a member can borrow many books)
  - Books → Loans (a book can be borrowed multiple times)
- **Many-to-Many**:
  - Books ↔ BookCategories via `Book_Category_Link` (a book can belong to multiple categories, and a category can include multiple books)

---

## Usage
1. **Create the database**:
   ```sql
   CREATE DATABASE LibraryDB;
   USE LibraryDB;
