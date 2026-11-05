**Introduction**

This page documents the implementation and verification of this project. This project shows how Python data structures, along with searching and sorting algorithms, can be used to manage contact information.

**Project Structure**

This project. contains of two Python files. The contacts_app.py file contains the application allowing with its command-line interface, while the test_contacts.py file holds the automated unit tests.

The application uses object-oriented programming with two classes: Contact and ContactManager. The Contact class stores the information of individual contacts, and the ContactManager class handles the management of contact collection.

**Contact Storage**

The application stores contacts in a Python dictionary named self.contacts, using the normalised email address as the key.

When adding a contact, the program removes any surrounding spaces from the email address and converts it to lower case. It checks that the email has a basic valid format that prevents duplicate email addresses.

It also makes sure that the name and phone number fields are not empty.

Using a dictionary allows average-case O(1) insertion, lookup, and deletion, making it efficient for accessing records by email address.

**Searching Implementation**

The application provides two searching methods. The find_by_email() method uses dictionary lookup to retrieve a contact using its email address. This has average-case O(1) complexity

The find_by_name() method searches through stored contacts to see if their names include the given text search. It uses case-intensive matching and allows for partial names.

This method has a time complexity of O(n) since it scans the entire collection of stored contacts.

**Updating and Deleting Contacts**


