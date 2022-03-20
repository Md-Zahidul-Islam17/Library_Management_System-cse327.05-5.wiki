**# PHP Coding Standard:**
**## Naming Conventions:**
**### Variable name:**
All local and global variables should be declared in lower case. In case of using multiple words in a single variable must be put with an underscore between two words. Ex:
_$price=100; (for single word variable)_
_$price_of_book=100; (for multiple words variable)_

Note: PHP variables start with a dollar sign($).


**### Constant name:**
Constants should be named with all capital letters. In case of using multiple words in a constant underscore must be used. Ex:
_define(“NAME”,  “Ashikul Bari”); (for single word constant)_
_define(“NAME_OF_CURRENCY”, “BDT”); (for multiple words constant)_


**### Function name:**
Function names must be in lowercase letters. For using multiple words in a single name, camel casing should be used. Ex:
_value(){} (for single word function)_
_getValue(){} (for multiple word function)_


**### Package and Module name:**
Package name should be in Capitalized word for single word package. In case of multiple word packages, it should be named in the pascal case. Ex:
_Foo (for single word package)_
_FooBar (for multiple word package)_


**### Class name:**
Class name should be in capitalized word for a single word class. For multiple word classes, pascal casing must be used. Ex:
_class Search{} (for single word class)_
_class SeachDatabaseConnection{} (for multiple word class)_


**### Exception name:**
As exceptions are classes, the exception must be used in pascal casing for multiple word exceptions. The exception name should end with the word “Exception”. Ex:
_throw new Exception(); (for single word exception)_
_throw new MyException(); (for multiple word exception)_


**## Indentation:**
Indentation should be equivalent to 5 whitespaces. Ex:
_if(book_price > 100)_
_…..statement;_


**## Documentation:**
Documentation must be in an easy format which should be understandable to everyone. Source code documentation should be in the following format:
_// This line computes the value for book price_
_// also print the value of the total price_
_….. _
_Statements_
_….._







