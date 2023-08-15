# 1. Introduction

## 1.1 Purpose
The purpose of this document is to outline the creation of a bug tracker, which is a program that keeps track of software errors.

## 1.2 Product Value
For large pieces of code, no developer can guarantee that the code will work exactly as intended for every user, in every case, without testing.
And often even with comprehensive test cases, errors that need to be fixed arise.
This is where a bug tracker is helpful.
A bug tracker is a program where users can report and keep track of bugs.
It manages bug fixing tasks and offers a streamlined process to provide and address software feedback.

## 1.3 Project Scope
This project aims to make developing quality software easier for software teams with a user-friendly application that tracks bugs and their status.
It will help developers assign error-fixing tasks and track their progress, 
which is particularly useful in teams as coordination is vital to develop a quality product efficiently.

## 1.4 Intended Audience and Use
For software developers, particularly teams of developers, this program is intended for tracking bugs and project targets when developing software.
While for regular users, this program is designed for reporting bugs they have experienced while using software.

# 2. Functional Requirements

## 2.1 Details of Operations for Each Page

### Navigation Bar (Not Signed In)
This navigation bar is located at the top of all pages where the user is not signed in.
It provides navigation to the following pages: Home, About, Privacy, Contact, and Login.

### Home Page
This it the first page the user sees when opening the web application and it welcomes the user and introduces the Bug Tracker to users.

### About Page
The About page further provides project details.

### Privacy Page
The Privacy page details how user data is handled and its security.

### Contact Page
The contact page contains the contact information of the project developer(s), so users can contact them should any questions or issues arise.

### Login Page
The login page integrates the Auth0 API, which boasts suspicious IP throttling and brute-force protection, for authentication and authorization.
The user can login with their unique username and password, their Google account.
If the user does not have a registered account, the user can select to sign up.

### Signed Out Page
After the user signs out of or deletes their account, they are directed to this page, which displays a message confirming their sign out or account deletion.

### Navigation Bar (When Signed In)
This navigation bar is located at the top of every page while the user is signed in.
It provides navigation to the following pages: My Dashboard, My Profile, My Tasks

### My Dashboard Page
The first page the user sees after login welcomes the user, displaying the user's profile photo and username.
Beneath the welcome message, projects that the user is a part of are displayed, and clicking on a project directs the user to the corresponding project's dashboard.
If the user is not part of any projects, then under the projects section is the message "No projects available. Join a project or create one.".
The search bar at the top of the page allows user to search for projects.
To the left of the search bar, there is a "Create Project" button, which when clicked brings up a form to create a new project.

### My Profile Page
This page displays the user's profile information, which includes the user's username, email, and profile photo.
Clicking on the username allows you to enter a new username, and clicking on "Browse" allows you to upload a new photo to change your profile photo to.
When uploading a new photo, a preview of the new profile image is provided.
After editing your profile information, clicking the "Save" button changes your profile information or notifies you of any issues with your changes.
There is also a "Delete Account" button, which when clicked on asks you to confirm the deletion before deleting your account.

### My Tasks
This page displays all the unfinished bug reports assigned to the user.
If there are no issues available, the page displays a message saying: "No tasks available. Join a project and assign yourself to one."

### Project Dashboard Page
This page displays the project's information, including the project name and developers.
It also displays the following statistics for the project: the number of bugs fixed, the number of bugs currently being fixed(pending bugs), and the number of new bug reports.
On this page, there is a "Report a Bug" button.
Clicking on this button displays a pop-up form where the user can fill out the details of the bug they experienced while using this project's software and submit a report.
To see the project's bug reports, click on "See Bug Reports" to be directed to the project's bug reports page.
If the user is a developer, clicking the "Delete Project" button at the bottom of the page will delete the project from the developer's account.
If the user is the only developer of the project, clicking on the delete button deletes the entire project.
Else, the developer is simply removed from the project, though their contributions remain.

### Bug Report Dialog Fields
The popup form that shows when the user clicks on the "Report a Bug" button has the following input fields:  
Summary: This field is for a summary of the bug. This is a required field.  
Software Version: This field is for the software version of the project the user was using when they experienced the bug. This is a required field.  
Device: This field is for the device the user experienced the bug on. It is not a required field.  
OS: This field is for the operating system the user experienced the bug on. This is a required field.  
Details: This field is for details that about the bug. This is a required field.  

### Project Bug Reports Page
This page displays all the bug reports of the project.
At the top right, there are three dropdown lists, one to choose the filter type, one to choose the sort type and one to choose the sort order.
You can filter reports by their progress status.
And there are four sort types to choose from: sorting by date, priority, severity, or the number of upvotes; you can choose whether to sort them in ascending or descending order.
By default, bugs are sorted by date in descending order(most recent first).
Clicking on a bug report directs the user to the bug report.

### Bug Report Page
This page displays the report given of a bug, as well as other information corresponding to the bug.
The other information includes the date the bug report was given, who the bug is assigned to, the bug's statuses, and such.
Developers of the project can assign a severity, a priority, a status, a help wanted tag, and developers to the bug.
If the severity and priority of a bug is unassigned, then they are displayed as "None" or a blank select until a developer assigns a severity or priority, respectively.
For priority and severity, there are three options: low, medium, and high.
With regards to the status of a bug, the default status is "NEW" after it's been reported, unless a developer updates it.
Developers can also assign developers to work on the bug by searching for developers and selecting the developer they want to assign.
To un-assign developers, developers can click on the remove icon beside the corresponding developer under "Assignees".
Meanwhile, for all users, an upvote button is available for users to encourage the developers to address the issue outlined in the report.
Finally, underneath all the bug report information is the comment section for the bug report, where users can comment on and provide feedback on bugs.

## 2.2 User Classes
Users who visit the bug tracker website are able to check out the bug tracker's information and register an account with the site.
Users who have an account have the following functionalities:
- Search for a project
- View project dashboard
- Make a bug report on a project
- See bug reports made on a project
- Make comments on bug reports
- Update profile information
- Delete account
Meanwhile, developers, who are users that are part of a project, in addition to the above functionalities, have the following functionalities for projects they are part of:
- Assign and un-assign developers to work on bugs
- Assign priority level, severity level, and statuses to bugs
- Remove themselves from projects

## 2.3 Data Handling
User account data is handled by the Auth0 service, while other data is stored in a MySQL database. The MySQL database schema is represented by the following physical database entity-relationship(ER) model:
![Bug Tracker ER model](https://github.com/IreneRSun/BugTracker/assets/93227340/9a5653b2-5e69-4ead-91fc-de5b0539959e)

## 2.4 Performance Requirements
This project assumes a medium sized database.
Under a good internet connection, the following conditions should be met:
- Searching for a project should take less than 1 seconds
- Project dashboard information should take less than 3 seconds to show up
- Bug reports of a project should take less than 3 seconds to display
- Sorting bug reports should take less than 3 seconds
- Adding a bug report to the database should take less than 5 seconds
- Making a comment on a bug report should take less than 3 seconds
- Updating profile information should take less than 1 second
- Deleting you account should take take less than 1 second
- Assigning and un-assigning developers should take less than 1 second
- Assigning a priority level, severity level, or status to a bug should take less than 1 second
- Removing a user from a project should take less than 1 second
To this end, the database uses data normalization to reduce redundancy and indexing to reduce search time.

## 2.5 Regulatory and Compliance Needs
Any user data is used solely for the functionalities described above and will not be disclosed to third-parties.

# 3. External Interface Requirements

## 3.1 User Interfaces

### Content Presentation
Content is presented using a web application template from ASP.NET.

### Application Navigation
Navigation bars are present for navigating between pages.

### User Assistance
Users can find developer contact information on the Contact page of the Bug Tracker website.
Users can also use the website itself to report bugs by making a bug report on the Bug Tracker project.

## 3.2 Hardware Interfaces
Supported Device Types
- Desktop
- Mobile

Communication Protocols
- Internet, for browser connection, API calls, and database connection

## 3.3 Software Interfaces
| Software Used | Usage |
| --- | --- |
| MySQL database | Storing user, project, and bug report information |
| Auth0 API | Authentication and authorization for login and registration |
| ASP.NET MVC Template | Template for bug tracker program |
| C# Language | Connecting various other software interfaces and implementing bug tracker functionalities |
| HTML Language | Creating web pages |
| CSS | Website design |
| JavaScript | Controlling logic of web pages |
| Browser that supports HTML, CSS, and JavaScript | Host bug tracking program |

## 3.4 Communications Interfaces
N/A

# 4. Non-Functional Requirements

## 4.1 Security
Sensitive information from sign in is handled by Auth0.
For more information, refer to the following: https://auth0.com/security.
Users should not share sensitive information on public forums, such as comment sections under bug reports, as such information will not be protected.

## 4.2 Capacity
Currently, this product uses a MySQL database for storing data under the assumption of less than 1 million users.
However, to scale for increasing volume demands, moving to a NoSQL database is recommended.

## 4.3 Compatibility
Detail the minimum hardware requirements for your software, such as support for operating systems and their versions. 

## 4.4 Reliability and Availability
Detail how often you expect users to be using your software and what the critical failure time is under normal usage. 

## 4.5 Scalability
Detail the highest workloads under which your system will still perform as expected. 

## 4.6 Maintainability
Detail how your application should use continuous integration so you can quickly deploy features and bug fixes. 

## 4.7 Usability
The bug tracking website and its features is accessible to anyone that creates an account and has access to internet.

# 5. Accreditations
The following cited resources were referenced for the making of this document.  

- Name: How to write a software requirement document (with template)  
Author: Team Asana  
Source: https://asana.com/resources/software-requirement-document-template  

- Name: A Guide to the Entity Relationship Diagram (ERD)  
Source: https://www.databasestar.com/entity-relationship-diagram/  
