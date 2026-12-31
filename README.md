# Library Book Management System (C++)

Assignment for **Object-Oriented Programming using C++** (`26BCA1C01` - BCA FS).

A simple console program using a `LibraryBook` class to store and manage book records in a library.

## Concepts Covered
1. Default constructor and parameterized constructor
2. Array of objects (3 books)
3. Accepting and displaying book details using member functions
4. Member functions defined outside the class using scope resolution operator (`::`)
5. Calculating total value of all books (`numberOfCopies × price`)
6. Accessing price of a selected book using a pointer
7. Updating number of copies using a reference parameter
8. Static data member to track total book records
9. Copy constructor demonstration
10. Displaying book title length using `string::length()`

## How to Run

Compile with `g++`:
```bash
g++ library_book_management.cpp -o library_book_management
```

Run:
- **Windows:** `.\library_book_management.exe`
- **Linux / macOS:** `./library_book_management`

## Sample Output

```text
--- Library Book Management System ---

Enter details for Book 1:
Enter Book ID: 101
Enter Book Title: C++ Primer
Enter Author Name: Stanley Lippman
Enter Number of Copies: 5
Enter Price: 650

Enter details for Book 2:
Enter Book ID: 102
Enter Book Title: Let Us C
Enter Author Name: Yashavant Kanetkar
Enter Number of Copies: 3
Enter Price: 400

Enter details for Book 3:
Enter Book ID: 103
Enter Book Title: Data Structures
Author: Lipschutz
Enter Number of Copies: 2
Enter Price: 500

--- All Book Details ---
Book 1:
Book ID: 101
Title: C++ Primer
Author: Stanley Lippman
Copies: 5
Price: 650
Total Value: 3250
-------------------------
Book 2:
Book ID: 102
Title: Let Us C
Author: Yashavant Kanetkar
Copies: 3
Price: 400
Total Value: 1200
-------------------------
Book 3:
Book ID: 103
Title: Data Structures
Author: Lipschutz
Copies: 2
Price: 500
Total Value: 1000
-------------------------

Total Value of All Books in Library: 5450

Enter book number (1-3) to view price using pointer: 2
Price of Book 2 (using pointer): 400

Enter book number (1-3) to update number of copies: 1
Enter new number of copies: 8

Updated Book Details:
Book ID: 101
Title: C++ Primer
Author: Stanley Lippman
Copies: 8
Price: 650
Total Value: 5200
-------------------------

Total Value of All Books in Library: 7400

Enter book number (1-3) to display title length: 2
Length of title "Let Us C": 8 characters

--- Copy Constructor Demo ---
Copied Book 1 Details:
Book ID: 101
Title: C++ Primer
Author: Stanley Lippman
Copies: 8
Price: 650
Total Value: 5200
-------------------------
--- Parameterized Constructor Demo ---
Book ID: 104
Title: C++ Programming
Author: Bjarne Stroustrup
Copies: 2
Price: 550
Total Value: 1100
-------------------------
Total number of book records: 5
```
