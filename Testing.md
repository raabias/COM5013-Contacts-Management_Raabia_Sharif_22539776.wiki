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

