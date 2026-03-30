Welcome to the object-oriented-SLMS wiki!  On this page, information will be included on the requirements for the system, the class diagram used, pseudocode preceding it, and a test strategy addressing how the requirements will be met. 


**1. Requirements: **

The Smart Library Management System will fulfil a set of functional and non-functional requirements.
System Functions:

_- allow members to log in to a secure account to view personal information on books borrowed._  
_- display a list of books available._  
_- allow members to search for books by author/title._  
_- allow members to borrow up to 5 books at a time, and return them._  
_- allow members reserve books that are currently borrowed._  
_- track a book's return by date, and possibly issue an overdue warning to members._

functions for librarians:

_- access book records within the system, adding, updating, and removing books_  
_- handle borrow and reserve requests from members_  
_- create simple reports such as a collection of overdue books_  


Non-functions of the system:

_- user interface should be accessible and simple, a basic menu-driven one._  
_- the program should be easy to maintain and debug._  
_- the program should be efficient and make good use of memory to react quickly to input._  
_- object oriented approach used:_  
    _--- inheritance simplifies the workflow by avoiding repitition of shared properties beneath base classes._  
    _--- encapsulation hides the internal data, maintaining privacy whilst allowing it to be used through methods._  
    _--- polymorphism allows a shared UI to display item types in different ways, depending on who is accessing data._
***

2. Class Diagram
TO BE INSERTED

***

3. Pseudocode for the system:  
When started, the program will initialize the database by creating an admin account, and adding a collection of books available.  

There is a continuous loop, which will manage the 3 different access levels, demonstrating inheritance from a base class - the user. There will be 3 kinds of user, each of which has their own seperate service options.  

-Librarians:  Used for librarians to manage the book records. They can add new books, update existing ones, or remove them from the system  

-Members (secure login): Members must verify their credentials. Once logged in, the system refreshes the books' status (Available vs. Borrowed). It also prevents members from borrowing over 5 books.  

-Search function: Users can search the books by title or author. Each book has it's own ID which can be used within the terminal rather than having to enter it's full name every time.  

Here it is below:  
--  
_INITIALIZE Library_
_CREATE Admin Librarian_
_ADD Sample Members and Books_

_LOOP.UNTIL choice IS "Exit"_
    _PRINT Menu (1. Librarian, 2. Member, 3. Search...)_
    _INPUT choice_
    
    _SWITCH choice_
        _CASE 1: // Librarian_
            _INPUT librarian_action (Add Book, Remove Book, etc.)_
            _EXECUTE corresponding Library method_
            
        _CASE 2: // Member_
            _IF login_member() IS TRUE_
                _INPUT member_action (Issue, Return)_
                _EXECUTE corresponding Library method_
            _END IF_
            
        _CASE 3: _
            _DISPLAY all books where is_available is TRUE_
    _END SWITCH_
_END LOOP  _
--  
