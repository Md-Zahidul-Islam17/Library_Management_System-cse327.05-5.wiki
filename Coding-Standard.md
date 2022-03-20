**<h1> PHP Coding Standard:</h1>**<br/>
**<h2> Naming Conventions:</h2>**<br/>
**<h3> Variable name:**</h3><br/>
All local and global variables should be declared in lower case. In case of using multiple words in a single variable must be put with an underscore between two words. Ex:<br/>
_$price=100; (for single word variable)_<br/>
_$price_of_book=100; (for multiple words variable)_<br/>

Note: PHP variables start with a dollar sign($).<br/>


**<h3>Constant name:</h3>**<br/>
Constants should be named with all capital letters. In case of using multiple words in a constant underscore must be used. Ex:<br>
_define(“NAME”,  “Ashikul Bari”); (for single word constant)_<br/>
_define(“NAME_OF_CURRENCY”, “BDT”); (for multiple words constant)_<br/>


**<h3> Function name:**</h3><br/>
Function names must be in lowercase letters. For using multiple words in a single name, camel casing should be used. Ex:<br/>
_value(){} (for single word function)_<br/>
_getValue(){} (for multiple word function)_<br/>


**<h3> Package and Module name:</h3>**<br/>
Package name should be in Capitalized word for single word package. In case of multiple word packages, it should be named in the pascal case. Ex:<br/>
_Foo (for single word package)_<br/>
_FooBar (for multiple word package)_<br/>


**<h3> Class name:</h3>**<br/>
Class name should be in capitalized word for a single word class. For multiple word classes, pascal casing must be used. Ex:<br/>
_class Search{} (for single word class)_<br/>
_class SeachDatabaseConnection{} (for multiple word class)_<br/>


**<h3> Exception name:</h3>**<br/>
As exceptions are classes, the exception must be used in pascal casing for multiple word exceptions. The exception name should end with the word<br/> “Exception”. Ex:<br/>
_throw new Exception(); (for single word exception)_<br/>
_throw new MyException(); (for multiple word exception)_<br/>


**<h2> Indentation:</h2>**<br/>
Indentation should be equivalent to 5 whitespaces. Ex:<br/>
_if(book_price > 100)_<br/>
_…..statement;_<br/>


**<h2> Documentation:</h2>**<br/>
Documentation must be in an easy format which should be understandable to everyone. Source code documentation should be in the following format:<br/>
_// This line computes the value for book price_<br/>
_// also print the value of the total price_<br/>
_....._<br/>
_Statements_<br/>
_....._<br/>







