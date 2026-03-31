Below is the Class Diagram for the SLMS.

Inheritance is shown between the User class and it's children classes, Librarian and Member. Both the Librarian and Member will share similar qualities as their base class, such as having an ID, password, and name associated with individual accounts.  

There is multiplicity between the Member class and Library class, and between the Books class and Library class, due to numerous cases of Members and Books being a part of a single library. 
 
However, both the Member and Books show aggregation relationships towards the Library, since both may exist outside the Library system itself before being registered into it.    
![Untitled](https://github.com/user-attachments/assets/ad7fe2eb-8c1d-4e00-9235-78fbebefa7d1)
