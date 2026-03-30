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