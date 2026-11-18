**Introduction**

This page records the development of my Contacts Management Application for this module. The aim of this project is to show how data structures and algorithms can be used to store, search, update, delete, and organise contact information.

**Project Planning**

My project involves developing a Contacts Management Application in Python. The main features are adding new contacts, searching for existing ones, updating contact information, deleting contacts, and displaying the contacts in alphabetical order.

The application stores contact records in a Python dictionary, uses linear search to look up contacts by name, and applies Merge Sort to sort the contacts alphabetically.

**Project Setup**

I set up a GitHub repository named COM5013-Contacts-Management to organise my project files and documentation. 

The project includes two primary Python files: contacts_app.py and test_contacts.py.

The contacts_app.py file holds the main application, while test_contacts.py contains automated tests to verify its functionality.

I also created a README file, GitHub Issues, and Wiki pages to manage the project documentation.

**Contact Management Implementation**

The application uses a Contact class to represent individual contact records and a ContactManager class to handle the stored data.

The ContactManager maintains a Python dictionary named self.contacts, where email addresses serve as unique keys.

Dictionaries offer average-case O(1) performance for insertion, look up, and deletion operations, making them ideal for efficient access to contact records.

The application supports adding, updating, and deleting contacts.

**Searching Implementation**

The application offers the two ways to search for contacts.

The find_by_email() method retrieves a contact by its email address using a dictionary lookup, which typically has an average-case time complexity of O(1).

The find_by_name() method performs a linear search through the stored contacts to find names that match the search text.

This process has a time complexity of O(n) because it scans the entire collection of stored contacts.

**Sorting Implementation**

The application uses Merge Sort to arrange contacts in alphabetical order. 

Merge Sort is a divide-and-conquer algorithm which splits a collection into smaller parts, sorts each par, and then merges them into a sorted whole.

This algorithm has a time complexity of O(n log n) in the best, average, and worse cases.

The application compares contact names in a case-insensitive way and uses email addresses as a secondary sorting key.


**Updating and Deleting Contacts**

The application allows users to update existing contact information.

The update feature can change details such as a contacts name, phone number, and address.

The delete function removes a contact from the dictionary by using their email address.

These operations show how dictionary storage can be used for managing contacts.

**Testing and Debugging**

I have included a Python unit file named test_contacts.py to verify the application's functionality. 

The tests cover contact management, searching, sorting, and boundary conditions.

I can run the automated tests with the following command:
python3 -m unittest -v

My testing recording will document the results from running the tests, any issues I come across, and any fixes I make.

The final testing evidence will be recorded in the Testing section of my GitHub Wiki

**GitHub Version Control**

I use GitHub to organise my project files and document development progress.

I created GitHub Issues for contact management, searching and sorting, boundary testing, and documentation.

The repository's commit history provides a record of all changes made to the project.

**Limitations and Future Improvements**

One limitation of the application is that contact information is only stored in memory, so all contacts are lost when the program closes.

An improvement would be to add persistent storage, such as using JSON files or an SQLite database.

Another improvement could include adding more input validation and performance testing using larger datasets.

**Improving Name Search Validation**

While testing, I found that searching for a contact with a blank name or just spaces would bring up every contact in the database instead of none. To fix this, Changed the find_by_name() method in contacts_app.py so now it gives back an empty list if the search input is empty.

I wrote a new automated test, test_empty_name_search, in test_contacts.py. This test checks both empty strings and searches made up only of spaces. During this process. I ran into an indentation error, but I fixed it before running the test again. 

Once I sorted that out, all 10 automated tests passed. I updated both Python files on GitHub to show what I had improved.

**Conclusion**

The Contacts Management Application shows how dictionaries, linear search, and Merge Sort can be combined in a Python program.

This project offers a chance to understand the connection between data structures, algorithm efficiency, and real-world software development.

Additional testing and evaluation will help find out areas needed for improvement in the application.





