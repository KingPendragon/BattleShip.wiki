**Functions**
* Include non-standard functions with 'using' if you intend to use them more than once.
* A non-standard function that is only being used once should have full namespace qualifications (i.e. System.DateTime.Now).

**Casing and Naming**
* Be consistent with casing.
* Use different naming conventions or cases for variables, constants and methods.
* Typically, variables are written with underscores in place of spaces or in camel case (i.e. my_variable or myVariable, not myvariable).
* Constants are almost always written in upper case, and should use underscores in place of spaces (i.e. MY_CONSTANT, preferably not MYCONSTANT, never anything else).
* Methods should be written with each word capitalized. Underscores in place of spaces are preferred, but not necessary (i.e., My_Statement, preferably not MyStatement, never anything else).
* Use meaningful names for variables (e.g. moneySpent instead of moneyVariable3).

**Comments**
* Write comments on their own lines, rather than on the same line as a statement or declaration.
* Begin comments with an uppercase letter and end comments with a period.
* Put a space between the delimiter (//) and the comment text.
* Do not create formatted blocks of asterisks around comments.

**Spacing**
* Always indent when appropriate.
* Don't write more than one statement or declaration on a single line.
* Place a blank line between method definitions and property definitions.
* Place the curved brackets surrounding methods, classes, etc. on their own line to clearly denote sections.

**Typing**
* Don't rely on a variable's name to denote its type.
* Use int instead of unsigned types.
* Explicit typing must be used if the value assigned is not obviously typed, including values returned from methods and objects.
* Implicit typing for variables is acceptable if the value assigned is obviously a certain type, though explicit typing is preferred.
* Implicit typing can be used to make object instantiation more concise (e.g. use 'var myVariable = new MyClass();' instead of 'MyClass myVariable = new MyClass();').

**Miscellaneous**
* Object initializers can simplify object creation compared to default constructors.
* Concise syntax is preferred when initializing arrays (i.e. 'string[] myArray = {"hello", "friend"};', not 'var myArray = new string[] {"hello", "friend"};').
* If you specify the size of an array, you must initialize the elements one at a time.
* Use && instead of & and || instead of | to avoid exceptions and increase performance.
* Use try-catch for exception handling.
