**Introduction**

This page evaluates the Contact Management Application created for this project. It shows how effective the Data Structures and algorithms have been used, along with any additional features, performance and improvements.

The application was written in Python using object oriented principles. It has many features including the ability to add, search, update, delete, and sort contacts.

**Evaluation of the Dictionary Data Structure**

The application uses a dictionary in Python to store contact information. With e-mails being unique.

A benefit of using a dictionary is the efficiency. The average time complexity of inserting, searching, and deleting from a dictionary is O(1). Contacts can usually be efficiently accessed using their email.

If we used a list in Python instead the search times for finding a specific contact would be O(n) time because many records may need to be examined.

Overall the dictionary does fit the needs of the application as it can be accessed efficiently using emails.

However dictionaries do have some disadvantages. In the worst case scenario the searching time can be O(n). Searching for contacts using their name still requires looking through the data.

**Evaluation of Linear Search**

Linear search can be used to search for contacts by name. this works by comparing all the contact records stored and seeing if they match.

The benefit of this is that it is simple to implement and allows many searches of names.

However, this does have a time complexity of O(n) as all of the contacts need to be looked at.

With more contacts more comparisons may be required.

An alternative would be to store an extra index for the contact names. This could make home searches faster but would increase the memory requirements and extra work would be needed to keep the index updated when new, edited, or deleted contacts are added.

Overall, for a small application it is a good balance between being simple and functional.

**Evaluation of Merge Sort**

Merge sort is used to organise contacts alphabetically.

This algorithm uses divide-and-conquer where smaller parts of the data are broken down, sorted, and then merged together.

Advantages of Merge Sort include its time efficiency with a best, average, and worst case of O(n log n).

This makes it more efficient for larger datasets than Bubble Sorrt, which has O(n²) average and worst-case time complexity.

However, Merge Sort does require additional memory for intermediate lists and merging operations

An alternative could be to use the built in sort function in Python. This will be very optimised.

By explicitly implementing Merge Sort, it shows knowledge of algorithm design and computational complexity.

**Evaluation of Object-Oriented Programming**

The Contact class is used to represent a single contact, while the ContactManager class is responsible for adding, updating, removing, and sorting.

This has been split into two classes to provide a better structure to the program. 

This also makes it much easier to maintain and test the application by looking at each individual method.

Overall, the program could be improved further by separating the command-line interface from the management of the data.

**Evaluation of Input Validation**

The application does some basic checks to help prevent incorrect contact details.

Email addresses are normalised and check that they follow basic format rules. It won't accept duplicate email addresses, since each one has to be unique.

When someone adds a contact, the app makes sure that important details such as names and phone numbers aren't left blank.

These checks help keep the records more reliable.

However, the validation could be better. For example, it could check whether phone numbers are in the right format and use stricter checks for email addresses.

**Evaluation of Testing**

The automated tests cover the key features, such as contact management, searching, sorting, and selected boundary conditions.

There are nine tests in total, and one of them uses 1,000 contacts.

Running these tests helps check if the application gives the right results.

However, just passing the automated tests doesn't mean the application is completely error-free.

Manual testing, trying out invalid inputs and checking performance would give better proof that its reliable.

**Limitations of the Application**

One big disadvantage is that there is no persistent storage.

Since the application keeps contact information in memory, all records disappear as soon as you close the program.

It also uses a command-line interface. This works well to show how the algorithms function, but it might feel awkward for people who aren't used to working in a terminal.

Searching for names takes O(n) time, so it could get slow if there are lots of contacts.

At the moment, the application doesn't offer features like contact categories, automatic backups or ways yo import and export records.

**Future Improvements**

One way to improve this is to add persistent storage with JSON or SQLite. That way, contacts would still be there after closing and reopening the application.

It might also help to build a graphical user interface using Tkinter. That would make the application simpler to use.

Phone numbers, email addresses , and other details could be checked more thoroughly with extra validation.

You could also add features such as advanced search, filtering, or categories for contacts.

Testing how it performs with different numbers of contacts would show more about how the chosen algorithms handle larger datasets.

**Overall Evaluation**

The Contacts Management Application shows how you can bring together different data structures and algorithms to solve real-world problems.

Using a dictionary makes looking up contacts by email quick, and linear search gives flexibility when matching names.

Merge Sort gives reliable O(n log n) sorting and is a good example of divide-and-conquer.

There are some disadvantages, such as no persistent storage, slower searching with bigger data sets and a need for more thorough testing.

Overall, the design is a solid starting point for showing how algorithms perform and how object-oriented programming works.

**Conclusion**

The Contacts Management Application shows how Python dictionaries, linear search, and Merge Sort can be used to handle contact records.

Each of these data structures and algorithms has its own benefits for different tasks.

The evaluation looks at what works well and what doesn't in these methods, and discusses ways to make the application more reliable, efficient, and easier to use.

