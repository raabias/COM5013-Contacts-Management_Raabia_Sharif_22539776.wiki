**Introduction**

This page describes the data structures and algorithms used in the Contacts Management Application. Written in Python, the application uses a dictionary to store contact details, linear search to locate contacts by name, and Merge Sort to arrange contacts alphabetically. The primary design priorities are efficiency, simplicity, and effective management of contact records.

**Choice of Data Structure**

The application stores records in a Python dictionary called self.contacts. Each contact is represented by a Contact object that includes a name, phone number, email address, and an optional postal address

The email address is used as the dictionary key because the application requires each stored email address to be unique. Before storing, email addresses are converted to lowercase and any surrounding spaces are removed.

A dictionary was chosen because it allows for efficient look up, insertion, and deletion operations. These operations have an average time complexity of O(1), though in the worst case, performance can degrade to O(n).

**Alternative Data Structures**

A Python list was considered as an option for storing contact information. Lists are simple to use and allow contacts to be stored in order. However, searching for a specific contact in an unsorted list takes O(n) time, as many records may need to be checked.

A dictionary is better suited for this application because contacts can be accessed directly by their email addresses. However, dictionaries have their limitations. Searching by name still involves scanning through the stored contact records, and the application uses extra memory when preparing contacts for sorting.

**Searching Algorithms**

The application supports searching by email address and searching by name.

Searching by an email address uses the dictionary's get () method. This provides O(1) average-case lookup performance.

Searching by name involves a linear search through the dictionary values. Each contact name is compared to the search text using case-insensitive matching, allowing users to find contacts by entering part of a name.

In this implementation, linear searching has a time complexity of O(n) because it checks every contact to find all matching results. While this is slower than a direct dictionary lookup for large data bases, it allows for flexible partial-name searches without needing an extra index.

**Sorting Algorithm**

Merge sort is used to display contacts in alphabetical order.

The algorithm splits the list of contacts into smaller parts, sorts the sections out, and merges them into a correctly ordered list.

Merge sort has a time complexity of O(n log n) in the best, average, and worst cases. It also needs O(n) additional space for the merging process.

The implementation compares contact names without case sensitivity and uses email addresses as a secondary ordering key.

**Alternative Sorting Algorithm**

Bubble Sort is another sorting algorithm option. However, its average and worst-case time complexity is O(n²), which makes it less efficient as the number of contacts grow.

Python's built-in sorting functions offer an alternative. they are highly optimised and typically achieve O(n log n) performance even in the worst case.

The application uses Merge Sort to illustrate a divide-and-conquer algorithm and to allow its operation to be explained and analysed.

**Object-Oriented Design**

The application uses two classes: Contact and ContactManager.

The Contact class defines individual contact records using Python's data class feature to specify their attributes.

The ContactManager class handles the dictionary and offers methods to add, search, update, delete, and sort contacts.

By separating contact details from management functions, the application becomes simpler to understand, maintain, and test

**Limitations and Future Improvements**

The current application stores contacts in memory, so all records are lost when the program closes. One way to improve this would be to save contacts to a JSON file or a database.

Another improvement could be to add indexing for name-based searches. This would speed up certain types of searches, though it would require extra money and ongoing maintenance.

The application could also benefit from more thorough input validation and performance testing and larger datasets.

**Conclusion**
The application involves dictionary storage, linear searching, and Merge Sort to show many methods of data management. The dictionary allows efficient operations based on email, while linear searching allows for flexible name matching. Merge Sort offers consistent sorting performance and shows an important algorithmic technique.

Together, the approaches form a basis for assessing data structure efficiency and algorithm performance in this project.



