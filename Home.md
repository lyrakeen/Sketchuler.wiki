# SKETCHULER
## OVERVIEW
 **Sketchuler** is a comprehensive desktop application for managing academic schedules. It allows users to efficiently assign classrooms, organize course timetables, and manage weekly schedules for students, instructors, and classrooms. Developed using Java and JavaFX, Sketchuler offers a user-friendly interface and SQLite integration for database management.
## INSTALLATION
### Prerequisites
* **Operating System:** Windows

* **Java Runtime Environment (JRE):** Version 8 or higher [Download here](https://www.oracle.com/java/technologies/javase-jre8-downloads.html).
### Windows Installation Guide
1. Clone the repository or [download the latest release](https://github.com/lyrakeen/SE-302-Project/releases).
2. Ensure all project dependencies are configured in your IDE.
3. Run the application via the Main class in your IDE.
### Features and Usage for Sketchuler:

**Data Import:**

* Easily import **Courses.csv** and **ClassroomCapacity.csv** files to load or update data within the application.

**Course Management:**
  
* Add, edit, or delete courses.
* Manage assigned classrooms, lecturers, and the course timetable dynamically.

**Instructor Management:**
  
* Add new instructors and manage their teaching schedules.
* Delete instructors while maintaining database consistency.

**Student Enrollment:**
  
* Enroll or remove students from selected courses.
* Avoid conflicts by dynamically checking the course schedule.

**Weekly Timetable:**
  
* Generate weekly schedules for students, instructors, and classrooms.
* Visualize schedules and resolve overlapping time slots dynamically.

## USER INTERFACE
![Screenshot_1](https://github.com/lyrakeen/SE-302-Project/blob/main/A.png)

![Screenshot_2](https://github.com/lyrakeen/SE-302-Project/blob/main/B.png)
![Screenshot_3](https://github.com/lyrakeen/SE-302-Project/blob/main/C.png)
## FILE STRUCTURE
**Database:** The system uses an SQLite database to store all data, ensuring efficient access and management.

**CSV Support:** The application supports importing data from two CSV files:
* [**Courses.csv**](https://github.com/lyrakeen/SE-302-Project/blob/main/Courses.csv): Contains course details.
* [**ClassroomCapacity.csv**](https://github.com/lyrakeen/SE-302-Project/blob/main/ClassroomCapacity.csv): Contains classroom capacity details.

## HELP
The application features an integrated help menu that provides detailed guidance on using the system. Users can access this feature from the "Help" menu item in the application. Internet access is not required to use the manual.

## REPORTING ISSUES
For bug reports or feature suggestions, users can open an issue on the GitHub repository for this project. Detailed feedback is encouraged to improve the application's functionality.
 
## PROJECT MANAGEMENT
This project is managed using Trello, which tracks progress and organizes tasks. Users can view the Trello board [here](https://trello.com/b/xxyFVlYh/se-302).

## DOCUMENTS
* **Design Document:** Milestone 2 - [Design Document (PDF)](https://github.com/lyrakeen/SE-302-Project/blob/main/MILESTONE%202%20-%20TEAM%2013.pdf).
* **Requirements Document:** Milestone 1 - [Requirements Document (PDF)](https://github.com/lyrakeen/SE-302-Project/blob/main/Software%20Requirements%20TEAM-13%20(Milestone%201).pdf).



