<h2>Scenario 01</h2>
<p>Title: Add Book <br/>
Actor: Librarian <br/>
Description: <br/>
Only Librarian can add new book in the library. New book will contain book name, author name, category name, book price.</p></br>
<p>Exception:
<ul>
<li>Internet Connection Error</li>
Pre condition:
<li>Add book will require book id</li>
<li>Add book also can be completed with book name, author name, category name and book price</li>
Post condition:
<li>Book added Successfully</li>
<li>Book added decline because of don’t give any required</li>
</ul></p>

<h2>Scenario 02</h2>
<p>Title: Search Book <br/>
Actor: Librarian & User<br/>
Description: <br/>
Both librarian and members can search for books. A "Search" bar will appear to conduct the function.<p/></br>
<p>Exception:
<ul>
<li>Internet connection error</li>
Pre condition:
<li>Recommendation only book name</li>
Post condition:
<li>Book not found because of not added that book in library</li>
<li>Search Book successfully</li>
</ul></p>

<h2>Scenario 03</h2>
<p>Title: About <br/>
Actor: Librarian & User<br/>
Description: <br/>
About is an option where the all information about this Library Management System and collaborators’ data will be stored.<p/></br>
<p>Exception:
<ul>
<li>Network error</li>
<li>Server busy/loaded</li>
<li>Database error</li>
</ul></p>

<h2>Scenario 04</h2>
<p>Title: Search user <br/>
Actor: Librarian<br/>
Description: <br/>
Search member will possible from librarian side. Librarian can see all users.  An option named “Registered Category” will appear containing user name, email, & mobile number.<p/></br>
<p>Exception:
<ul>
<li>Sever busy</li>
<li>No internet Connection</li>
Pre condition
<li>Librarians have to input correct information of user</li>
Post condition
<li>User found and showing the information of the user</li>
</ul></p>

<h2>Scenario 05</h2>
<p>Title: Book list <br/>
Actor: Librarian & User<br/>
Description: <br/>
Booklist is important to check a specific book’s availability. Booklist function will show all the books with information in a list and it will contain boom name, author name, and price.<p/></br>
<p>Exception:
<ul>
<li>Network error</li>
<li>Server busy</li>
Pre condition
<li>Already a user? sign in</li>
<li>If already a user, log in</li>
Post condition
<li>Give authentic password</li>
<li>Logged in successfully</li>
</ul></p>

<h2>Scenario 06</h2>
<p>Title: Delete book <br/>
Actor: Librarian<br/>
Description: <br/>
Only librarian can remove book just by entering the book id from library management system.<p/></br>
<p>Exception:
<ul>
<li>Internet connection error</li>
Pre condition
<li>To remove book, librarian will need to click the 'Delete" button</li>
Post condition
<li>Successfully deleted book</li>
</ul></p>

<h2>Scenario 07</h2>
<p>Title: Issue Books <br/>
Actor: Librarian<br/>
Description: <br/>
Only member can issue books.<p/></br>
<p>Exception:
<ul>
<li>Internet connection error</li>
Pre condition
<li>To issue a book, book name, author name and student ID is required.</li>
Post condition
<li>Book found</li>
<li>Book not available</li>
</ul></p>