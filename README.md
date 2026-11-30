# BookTracker
 A simple command-line tool that helps readers track and organize their reading lists and manage their personal libraries.

## The Problem + Goal
 It can get tricky to manage a bunch of different lists of books (to be read, currently reading, finished). This solves the problem because it provides a convenient interface to safely store reading data without losing your data between sessions.

## How it Works
BookTracker runs through a continuous terminal loop that loads saved data when it starts. It instantly saves updates to a local JSON file.

## MVP Scope - Version 1.0
- [x] Main Menu: A continuous loop that provides an easy way to navigate the options.
- [x] Add Books: Ask user for title of the book they want to add to a list
- [x] Remove Books: Allow user to remove a book from a list
- [x] View Lists: Display the different lists of books directly in the terminal.
- [x] Saving Data: Save the reading data locally to json file each time it's updated.

![System Diagram](UpdatedSystemDiagram.png)

## Future Plans
- [ ] Be able to move books between the different lists
- [x] Random Book: Choose a random book to read from the list of books to be read
- [ ] Rating System: Rate finished books.
- [ ] Progress: Tracking the progress of the book currently being read and when it's finished.

## Tech Stack
- Language: Python 3
- Built-In Library: Json, Random

## Setup Instructions
1. Make sure you have python 3 and git installed on your system.
2. Clone the repository: git clone https://github.com/medhabhupathiraju33/BookTracker.git
3. Navigate into the project folder: cd BookTracker
4. Run the program in your terminal: python3 main.py

## Example Usage
```text
Main Menu:
1. Add a book to a list
2. Remove a book from a list
3. View book lists
4. Random book selection
5. Exit
Enter the number that corresponds to the option you want to choose: 3

 ----- BOOK TRACKER -----
To Be Read: ['To Kill a Mockingjay', 'The Great Gatsby']
Currently Reading: []
Finished: []
-------------------------


Main Menu:
1. Add a book to a list
2. Remove a book from a list
3. View book lists
4. Random book selection
5. Exit
Enter the number that corresponds to the option you want to choose: 1

1. To Be Read
2. Currently Reading
3. Finished
Which list do you want to add a book to? Enter the number that corresponds to the option you want to choose: 1   
Enter the name of the book you want to add: The Hobbit
Successfully added 'The Hobbit'.

Main Menu:
1. Add a book to a list
2. Remove a book from a list
3. View book lists
4. Random book selection
5. Exit
Enter the number that corresponds to the option you want to choose: 2

1. To Be Read
2. Currently Reading
3. Finished
Which list do you want to remove a book from? Enter the number that corresponds to the option you want to choose: 1
Enter the name of the book you want to remove: The Hobbit
Removed 'The Hobbit' from To Be Read.

Main Menu:
1. Add a book to a list
2. Remove a book from a list
3. View book lists
4. Random book selection
5. Exit
Enter the number that corresponds to the option you want to choose: 3

 ----- BOOK TRACKER -----
To Be Read: ['To Kill a Mockingjay', 'The Great Gatsby']
Currently Reading: []
Finished: []
-------------------------


Main Menu:
1. Add a book to a list
2. Remove a book from a list
3. View book lists
4. Random book selection
5. Exit
Enter the number that corresponds to the option you want to choose: 5
Goodbye.
```

## Demo
[Video Walkthrough](https://youtu.be/_OmF4D6_AtE)

## Author
Medha Bhupathiraju, https://github.com/medhabhupathiraju33/
