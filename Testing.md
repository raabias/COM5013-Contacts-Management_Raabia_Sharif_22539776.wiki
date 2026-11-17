**Introduction**

Testing plays an important role in developing the Contacts Management Application, as it verifies whether the program functions correctly and fulfils its intended requirements. The application, built using python, allows users to add, search, update, delete, and sort contact information. Testing is important to detect errors, make sure the programs reliability, and assess the performance of the implemented algorithms under various conditions.

The project includes a python file named test_contacts.py, which contains automated tests for the main application. The testing process emphasises functional testing, unit testing, boundary testing, and verifying algorithm accuracy.

**Testing Approach**

The application relies on automated unit testing to check each function and see if the actual outputs match what's expected. This shows whether the methods work as they should. 

Tests cover dictionary operations like searching, updating, deleting, sorting, and checking edge cases. Testing also helps decide if the algorithms and data structures chosen for the application are a good fit.

**Automated Test Cases and Results**

Here are the results from running the Python files in a different testing environment.


| Test Case | Expected Result | Recorded Result |
|---|---|---|
| Empty contact collection | Empty sorting result and appropriate response to missing records | Pass |
| Case-insensitive email search | Correct contact is returned regardless of capitalisation | Pass |
| Duplicate email address | Duplicate contact is rejected | Pass |
| Invalid email address | Invalid email is rejected | Pass |
| Name searching | Matching contact is found using partial-name searching | Pass |
| Update contact | Contact details are updated correctly | Pass |
| Delete contact | Contact is removed successfully | Pass |
| Merge Sort | Contacts are arranged alphabetically | Pass |
| 1,000 contacts | All contacts are retained in the sorted output | Pass |

Another automated test was added to see how the application deals with searches where the name field is left empty. This test makes sure that if you enter a blank string or just spaces, you don't get any matching contacts. Once the search function was fixed, all 10 automated tests passed.

**Testing Contact Management**

Contact management testing checks if you can add, update, and delete records properly.

The app keeps contact details in a Python dictionary, using email addresses as unique keys. This makes it easy to find and manage each record.

Automated tests showed that you can update contact details and that once you delete a contact, you can't find it by searching for its email address.

A test for duplicate emails also showed the app won't accept an email address that's already in the dictionary.

**Testing Searching Algorithms**

You can search in the application by email address or name.

When you search by email, the system uses a dictionary lookup. This usually gives O(1) average-case time complexity. In testing, the app found contacts by email even when the capitalisation was different.

Searching by name works differently. The app goes through each stored contact one by one, using linear search. It matches names in a case-sensitive way and allows partial matches.

The name search test worked as expected. The contact matching the search term was found.

Linear search takes O(n) time because it has to look at every contact in the list.

**Testing Merge Sort**

The application sorts contacts alphabetically using Merge Sort.

Merge sort works by breaking a list into smaller parts, sorting those parts, then merging them back together.

Sorting tests showed that the contacts appeared in the correct alphabetical order. 

Merge Sort's time complexity is O(n log n) for best, average and worst cases.

The functional test checks if the output is correctly sorted, but doesn't measure how long the algorithm takes to run.

**Boundary Testing**

Boundary testing checks how the application deals with unusual situations and different sizes of data.

The automated tests covered an empty contact list, repeated email addresses, invalid email addresses, and a set with 1,000 contacts.

These tests all passed, according to the record results.

When tested with 1,000 contacts, the application returned the right number of records after sorting.

However, this doesn't show how it would perform with much bigger data sets or guarantee that it handles every possible input correctly.

**Automated Test Execution**

I ran the automated tests in Visual Studio Cod on 12 November 2026, using Pythons built-in unites framework.

To do this, I used the command python3 -m unites -v.

The application based all ten automated tests. There were no failures or errors in the results.

Tests executed: 10

Tests passed: 10

Tests failed: 0

Errors: 0

Execution time: 0.006 seconds

Overall result: PASS

The results show that the application passed all ten test cases run in this application. There will be more testing and evaluation to check how reliable the application is and to find any limitations.

**Testing Evidence**

The Contacts Management Application was tested in Visual Studio Code to make sure its main features worked as intended. Screenshots were taken during these tests to show how the application functions.

These screenshots capture contacts being added, searched by email and name, updated, deleted, and shown in alphabetical order. The tests confirmed that the application carried out each of these actions as expected.

Automated tests were run using Python's unit tests framework. The command python3 -m unittest -v was entered in th VS Code terminal. The output showed that all nine tests passed, with no failures or errors.

The screenshots back up the applications behaviour and show the results from testing.

Adding a Contact

<img width="787" height="370" alt="image" src="https://github.com/user-attachments/assets/58abeb8a-f7b7-40e3-87db-0250828f2de2" />



Searching by Email

<img width="533" height="242" alt="image" src="https://github.com/user-attachments/assets/0738b5b9-e48a-48ae-9304-caf3fe8bdb6e" />


Searching by Name

<img width="544" height="246" alt="image" src="https://github.com/user-attachments/assets/7e67f8a6-276e-4f13-b135-f59799199bd5" />


Updating a Contact

<img width="545" height="243" alt="image" src="https://github.com/user-attachments/assets/6b2117a2-d05c-40dc-973d-e690054b194d" />


Deleting a Contact

<img width="545" height="222" alt="image" src="https://github.com/user-attachments/assets/b6e1de30-8f35-477c-9df3-437ac02838d8" />


Alphabetic Sorting

<img width="544" height="229" alt="image" src="https://github.com/user-attachments/assets/62eaf005-3cbe-4f77-88b8-0e0897abf412" />


Automated Testing

<img width="1321" height="566" alt="image" src="https://github.com/user-attachments/assets/b4ac2798-7a77-4f4b-90a0-6f85e9ad3d31" />




**Limitations of Testing**

The automated tests that were run all passed, but they don't check every possible case.

It would help to test what happens with missing data, unexpected characters, collections with just one contact and other invalid inputs.

Running performance tests on datasets of 100, 1,000, and 10,000 contacts could show how long searches and sorts really take.

This data would let us compare real performance with what Big O complexity predicts.

**Conclusion**

Testing is a an important way to correct and evaluate the reliability of the Contacts Management Application.

The testing approach covers dictionary operations, searching, sorting, input validation and selected boundary conditions.

This allows automated testing to be used to test specific methods. Manual testing can also be used and screenshots taken to show that the application works correctly.

The results from testing will show if the features have been used correctly and if there are any areas for improvement.
