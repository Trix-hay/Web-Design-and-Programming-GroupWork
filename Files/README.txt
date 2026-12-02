Course Registration System: Group Project Module 3
For CSCI 330: Web Design and Programming

Drew Martin, Maisee Carrier, Beatrice Hayfron, Drew Martin

This project is a completion of our semester-long project that allows users to search and enroll for classes and professors as well as register/drop courses. It utilizes HTML and CSS to create a simple, visually pleasing course registration system. JavaScript is also used to provide form validation and provide users with feedback about their responses. In this module, Node.js and SQLite were also introduced to provide server-side connections that make the application ready for use.

The technologies this application is meant for are computers and mobile devices on a browser. The server must be started via a terminal, and the site can then be accessed by entering "localhost:5678" in a browser.

The directory was reorganized heavily for this module to meet the requirements of an Express server. All necessary files are contained within an overarching "Files" folder. This folder contains the README.txt document, the AI usage report, and two additional folders titled "public" and "database". The "public" folder contains all HTML pages, as well as the CSS stylesheet and the validation.js file. The "database" folder contains multiple JavaScript files, including the server (server.js) and the database setup file (setup.js). This folder also includes the database file (courseRegistration.db), which gets created when setup.js is ran, and the package.json file, which is a manifest file that get created after running the npm package manager. Finally, this folder includes a "node_modules" folder that is created when the server is developed. This folder contains all of the necessary modules for running a node.js/Express server.

To execute this project, the following software must be installed: Node.js, Express, SQLite. This project uses the 26.13.0 version of Node.js. The project will not require you to install dependencies since these are the only software components required to run the project.

To set up the project, first ensure you have all of the required software and dependencies installed (mentioned above). The database has already been created, initialized, and populated with some basic data. The database includes some sample information so portions of the project can be tested independently of other pages and the routes they use. If the database is not present for any reason, a user can create and initialize it by running the command "node setup.js" from the proper directory (you may have to move into the "database" folder if you are not already there). This will create a file called courseRegistration.db, which will contain 4 empty tables. These tables are called: Students, Instructors, Courses, and Registration. These tables will be empty to start.
	
To populate the database tables with some sample data (optional), run the command "node testQueries.js". This will add some sample data into all of the tables, but is not required for the project to work. If you do not populate the database, it is recommended that you start by adding courses, students, and instructors before moving to other pages on the site.

The project starts by running the server from a terminal (command: node server.js). Ensure you are in the correct directory in your terminal before trying to start the server. The site can then be accessed by entering "localhost:5678" in a browser. Entering this will take you to the home page of the website. From there, it is easy to navigate from page to page with no issue. Users can enter or select information on each form and submit it. This module sends the submitted form input into the database via Express routes. Validation errors are displayed in the console if the user fails to provide valid and/or required input in the form. The header on each page (Course Registration System) functions as a link back to the home page so users can navigate easily from any form page back to the home page. The manuals also include the navigation pane seen on the home page for simplicity purposes.

All pages besides the Home Page and the Manuals include some form of validation. This validation is implemented using RegEx (Regular Expressions). 

On the Enroll Student page, the required fields are: student's first name, student's last name, and student's email address. 
On the Add Instructor page, the required fields are: instructor's first name, instructor's last name, and instructor's email address.
On the Add Course page, the required fields are: year, course prefix, course number, course section, credit hours, instructor's first name, instructor's last name, and enrollment cap.
On the Register Course page, the required fields are: student's first name, student's last name, year, course prefix, course number, and course section.
On the Drop Course page, the required fields are: student's first name, student's last name, year, course prefix, course number, and course section.

Any name field (first and last, student or instructor) all must be a string that can include spaces, hyphens, and apostrophes.
Any email field must begin with either 2 or 3 letters, followed by exactly 3 digits and then "@marietta.edu".
Any year field must consist of 4 digits and can not be before 2026.
Any course prefix field must be either 3 or 4 capital letters.
Any course number field must have exactly 3 digits and be between 100 and 499.
Any course section field must have exactly 2 digits.
Any credit hours field must be between 0 and 4.
Any enrollment cap field must be a number with 2 digits.

To test the major features of this module, go to any of the 5 pages with forms and enter some information in some or all of the fields. Once valid input has been submitted, a pop-up message will appear in the browser displaying the content that has been received. If no pop-up is displayed, one or more of the fields has not been validated. To gain more specific information about where the error is coming from, please examine the console via the developer tools of your browser. An error will print and specify what kind of validation error is occurring. 
On the Add Course page, a feature has been implemented that helps handle the display of the available times for courses depending on the value selected for "Days Offered". To test this feature, I would change the value of the Days Offered field and watch as different lists appear and disappear. 

Our group did not complete any extra credit opportunities for Module 3. Our group completed one extra credit opportunity for Module 2. We added 5 additional validation rules that help make the site more realistic. One of these rules is in the Add Course form, where the Course Name must be between 5 and 50 characters. The rule in that form verifies that the input for the department field is between 2 and 50 characters. The other 3 rules are in the Enroll Student form. The first rule in this form verifies that the student's first name is between 2 and 20 characters. The same type of rule is also applied to the student's last name and the major.





