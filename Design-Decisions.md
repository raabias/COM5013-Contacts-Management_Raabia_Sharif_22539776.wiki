## Introduction
This page describes the data structures and algorithms used in the Contacts Management Application. Written in Python, the application uses a dictionary to store contact details, linear search to locate contacts by name, and Merge Sort to arrange contacts alphabetically. The primary design priorities are efficiency, simplicity, and effective management of contact records.

## Choice of Data Structure
The application stores records in a Python dictionary called self.contacts. Each contact is represented by a Contact object that includes a name, phone number, email address, and an optional postal address

The email address is used as the dictionary key because the application requires each stored email address to be unique. Before storing, email addresses are converted to lowercase and any surrounding spaces are removed.
