# IT 230 Final Project: Student Registration Application

**John Salesky**

## Application Requirements and Goals

The goal of this project was to develop a student registration application using C#. The application allows students to select from seven available courses, register for courses, and view their current registrations. Each course is worth three credit hours, and students cannot register for more than nine credit hours or register for the same course twice. I developed both a Console application and a Windows Presentation Foundation (WPF) application to meet these requirements.

## Development Strengths

One thing I think I did particularly well was implementing input validation and error handling. I made sure that the applications could handle invalid selections, duplicate registrations, and attempts to exceed the maximum credit hours without interrupting the registration process. I also improved the Console application by automatically sorting registered courses into numerical order and formatting the output to make it easier to read.

## Console and WPF Application Designs

Both applications accomplish the same goal but provide different ways for users to interact with the program. The Console application uses a numbered menu, keyboard inputs, confirmation messages, and a Y/N prompt to continue or exit the registration process. The WPF application uses a graphical interface with a drop-down menu, registration button, registered courses list, and total credit hours display.

I kept the user in mind by providing clear instructions and immediate feedback. In the WPF application, successful registrations are displayed in green, while error messages are displayed in red. I also made the credit hours field read-only to prevent users from manually changing their totals. Both designs were successful because they allowed students to complete the registration process while receiving clear feedback when something went wrong.

## Debugging and Coding Strategies

My approach to debugging involved testing different situations and comparing the program's output with the expected results. I tested successful registrations, duplicate courses, invalid inputs, missing course selections, and attempts to exceed the credit hour limit. I used conditional statements, Boolean logic, loops, methods, and input validation to ensure that the applications behaved correctly.

I also separated different responsibilities into methods, such as validating course selections and calculating credit hours. In future projects, I can use these same techniques to make my code easier to understand, maintain, and troubleshoot. Testing both valid and invalid inputs will also help me identify problems before users encounter them.

## Innovation and Overcoming Challenges

One area where I had to be innovative was improving how registered courses were displayed in the Console application. I used an array to store the course selections, filtered out unused selections, and sorted the remaining courses into ascending order. I also adjusted the punctuation based on how many courses the student had registered for.

Another challenge was adapting the registration logic from a text-based application to a graphical interface. Instead of relying on repeated keyboard prompts, the WPF application uses event-driven programming to respond to button clicks and update the interface. This project helped me understand how the same software requirements can be implemented using different application designs while still meeting the needs of the user.
