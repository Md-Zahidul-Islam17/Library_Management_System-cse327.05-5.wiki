<h1>SRS Chapter 1</h1>
<h2>Introduction</h2>
<p>With the increase in the number of readers, better management of library system is required. The Library management system focuses on improving the management of libraries in a city or town. “What if an user can check whether in the library a book is available or not without even going there?” or “user can issue a book from his/her home!”. The Integrated Library Management system provides the user the ease of issuing book from a library within their town through web platform.</p>
<h2>1.1 Purpose</h2>
<p>The purpose of this project is to maintain the details of books and library members. But the main purpose of this project is to maintain an easy circulation system between clients and admin, to issue or search or borrow books from the library and maintain details about the user such as address, phone number. Moreover, the user can check all these features from their home.</p>
<h2>1.2 Intended Audience</h2>
<p>The team members of Innovative library Solutions. This document will be reviewed frequently by the above audiences to check if the different phases of the project are being completed by meeting the given requirements. If there are any changes in the requirements in the course of the project they must be included in this document by making the necessary changes.</p>
<h2>1.3 Intended Use</h2>
<ul>
<li>Software Project managers</li>
<li>Software Engineers</li>
<li>Software Developers</li>
<li>Library Organizers</li>
</ul>
<h2>1.4 Product Scope</h2>
<p>Project title: Library Management System</p>
<p>Prepared by: Students of North South University, Dhaka, Bangladesh</p>
<p>Project justification: This project is basically updating the manual library system into an web based application so that the users can know the details of their account, availability of books, etc.</p>
<p>Product Characteristics and Requirements: 
<ul>
<li>Secured Database</li>
<li>Search feature</li>
<li>Checking availability of books</li>
</ul>
</p>
<p>Project Management Deliverables: Project plan, Research finding report, Work breakdown structure, The scope statement, Project charter, Training manuals, lessons learned report, etc.</p>
<p>Product-related deliverables: Research reports, design documents, software code, hardware, test plan, project benefit measurement plan, etc.</p>
<p>Project Success Criteria: Our main goal is to complete this project within the allotted deadline and also within the budget allotted. It is necessary to develop a method for capturing the benefits while the library management system is being developed, tested, and after it is rolled out. If the project takes a little longer to complete or costs a little more than planned, the firm will still view it as a success if it has a good payback and helps promote the firm’s image as an excellent management organization</p>
<h2>1.5 Risk Definitions</h2>
<p>There is no market risk. But there can be a risk of finding all kinds of books such as a university student needs different kinds of books, so, a lot of books should be stored in the database and for that database should be in huge size. A huge database can slow down processing. This point should be in mind while developing the system.</p><br/><br/>
<h1>SRS Chapter 2</h1>
<h2>Overall description</h2>
<p>Product perspective: The implementation of Library Management starts with entering and updating master records like book details, library information. The proposed Library Management System will take care of the current book detail at any point in time</p>
<p>Product function: The main purpose of this project is to reduce the manual work. This software is capable of managing book issues.</p>
<p>This system will provide search functionality to facilitate the search for resources. This search will be based on various categories. Book name or author name.</p>
<h2>2.1 User Classes and Characteristics</h2>
<p>User module: In the user module, the user will check the availability of books.</p>
<p>Administration module: The following are the submodule in the administration module.</p>
<ul>
<li>register user</li>
<li>entry book details</li>
<li>book issue</li>
</ul>
</p>
<p>A librarian who will be acting as the controller and he will have all the privileges of an administrator.</p>
<h2>2.2 User Needs</h2>
<p>The software provides a good graphical interface for the user any administrator can operate on the system, performing the required task such as create, update, viewing the details of the book. The user of this product needs not be a computer expert. Even an active user can also operate the system. The user interfaces are to be made so simple that anybody can be comfortable in working with the system in just a few minutes. The basic things which are required in a user are:
<ul>
<li>User should know what the computer is</li>
<li>User should understand English</li>
<li>User must know which key (button or keyboard) does what</li>
<li>User must have experience in library management</li>
</ul>
</p>
<p>Problem statement:</p>
<ul>
<li>File lost:
When a computerized system is not implemented file is always lost because of the human environment. Some times due to some human error there may be a loss of records.</li>
<li>File damaged:
When a computerized system is not their file is always lost due to some accident like spilling of water by some member on file accidentally. Besides some natural disasters like floods or fires may also damage the files.</li>
<li>Difficult to search record:
When there is no computerized system there is always a difficulty in searching of records if the records are large in number.</li>
<li>Space consuming:
After the number of records becomes large the space for physical storage of file and records also increases if no computerized system is implemented.</li>
<li>Cost consuming:
As there is no computerized system to add each recording paper will be needed which will increase the cost for the management of the library.</li>
</ul>
</p>
<h2>2.3 Operating Environment</h2>
<p>The product will be operating in the windows environment. Also, it will be compatible with the IE 6.0. Most of the features will be compatible with the Mozilla Firefox & Opera 7.0 or higher version. The only requirement to use this online product would be an internet connection. Books and student maintenance modules are also included in this system which would keep track of the students using the library and also a detailed description of the books a library contains. With this computerized system, there will be no loss of book record or member record which generally happens when a non-computerized system is used.</p>
<h2>2.4 Constraints</h2>
<ul>
<li>The system database used should be an open-source technology</li>
<li>The downtime of the system should be less than 10 min</li>
<li>RAM usages should not exceed 1024MB</li>
<li>This system software size should not exceed 1GB</li>
</ul>
<h2>2.5 Assumptions</h2>
<p>It is assumed that the optimum internet connectivity speed will be more than 512 Kbps. If the bandwidth is less than this then the transaction completion will take more time to processed and be complete. The product is designed for both the Users and Library Admin. It will be a helpful product in a very effective way as it will reduce the tiresome workload from both users and library admin.</p><br/><br/>
<h1>SRS Chapter 3</h1>
<h2>Requirements</h2>
<h2>3.1 Functional Requirements</h2>
<ol>
<li>Sign in: <br/> As a User<br/>I want to sign into a Library Management System<br/>So that, I can create an account in the Library Management System.<br/>
Confirmation/Acceptance:
<ul>
<li>User need to give a username and password</li>
<li>User also need to confirm the password</li><br/>
</ul>
</li>
<li>Log in: <br/> As a User<br/>I want to sign into a Library Management System<br/>So that, I can access into the system to add books from the system.<br/>
Confirmation/Acceptance:
<ul>
<li>User need to input username and password</li>
<li>If the username and password do not match properly, user will not be able to log in.</li><br/>
</ul>
</li>
<li>Search book: <br/> As a User<br/>I want to search books<br/>So that, I can find those easily.<br/>
Confirmation/Acceptance:
<ul>
<li>User can search in multiple ways</li>
<li>The book list will appear with the book information and also availability</li><br/>
</ul>
</li>
<li>Add book: <br/> As a User<br/>I want to add books.<br/>So that,  I can store the library with more books that can be useful for others.<br/>
Confirmation/Acceptance:
<ul>
<li>User can edit book information with existing book id</li>
<li>Usercan add books with the book information</li>
<li>The book information will contain book id, title, author name, category name, book price.</li><br/>
</ul>
</li>
<li>Book list: <br/> As a User<br/>I want to check the book list to check the availability.<br/>So that, I can know whether I can add books or not.<br/>
Confirmation/Acceptance:
<ul>
<li>Book list function will show all the books with information on a list</li><br/>
</ul>
</li>
<li>Remove book: <br/> As a User<br/>I want to remove books.<br/>So that, I can exchange those with newer editions.<br/>
Confirmation/Acceptance:
<ul>
<li>Remove book option will be very simple. User just need to press the 'Delete' button.</li><br/>
</ul>
</li>
<li>Menu bar: <br/> As a User<br/>I want a menu bar.<br/>So that, I can access to respective functions.<br/>
Confirmation/Acceptance:
<ul>
<li>Manu Bar option will help to maintain the system easily</li>
<li>Manu bar has all the functions in one place</li><br/>
</ul>
</li>
<li>Log out: <br/> As a User<br/>I want to log out.<br/>So that, I can secure my account.<br/>
Confirmation/Acceptance:
<ul>
<li>User logout just pressing the log out button</li><br/>
</ul>
</li>
</ol>
<h2>3.2 Non Functional Requirements</h2>
<ul>
<li>Availability Requirement: The system is available 100% for the user and is used 24 hours a day and 365days a year.</li>
<li>Efficiency Requirement: Mean Time to Repair (MTTR) – Even if the system fails, the system will be recovered back up within an hour or less.</li>
<li>Accuracy: The system should accurately provide real-time information taking into consideration various concurrency issues. The system shall provide 100% access reliability.</li>
<li>Performance Requirement: The information is refreshed depending upon whether some update shave occurred or not in the application. The system shall respond to the member in not less than two seconds from the time of the request submittal. The system shall be allowed to take more time when doing large processing jobs. Responses to view information shall take no longer than 5seconds to appear on the screen.</li>
<li>Reliability Requirement: The system has to be 100% reliable due to the importance of data and the damages that can be caused by incorrect or incomplete data.</li>
</ul>
