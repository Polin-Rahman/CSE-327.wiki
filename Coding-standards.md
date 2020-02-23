                                            ***Java Coding Standards***

                                        ****Basic JAVA Coding Rules to Follow****

1.Use descriptive and appropriate names for all identifiers 
2.Comment every 3-7 lines of code.

                                             **** Naming convention****

1.Use descriptive names for all variables, function names, constants, and other identifiers.
2.Use single letter identifiers only for the counter in loops.
3.class names start with an upper case letter.
4.Variable names start with a lower case letter. 
5.Method names start with a lower case letter.
6.Multi-word identifiers are internally capitalized.
7.Do not use hyphens or underscores to separate multi-word identifiers 

*** Example
float sumOfSquares = 0;
final int DAYS_IN_YEAR = 365

                                       ****Comments: Classes****

Every class should be preceded with a descriptive comment using the "JavaDoc" notational convention.
The comment should describe its purpose of the class.
Class names start with an upper case letter.


                                         ****Example****
/**
 * Stores the first, middle, and last names for a president. 
 */
class President {
   //code...
}
                                           ****Comments: Methods****

Every method definition should be preceded with a descriptive comment using the "Javadoc" notational convention.
The comment should include a description of the method, the name and description of each parameter, a description of the return value, and the name and description of any exceptions thrown within the method using Javadoc keywords and formatting.
 

****Example
print(), sleep(), setSalary()

                                       ****Comments: Public variables****

Every public variable should be preceded with a descriptive comment using the "Java Doc" notational convention. The comment should describe the purpose for the public variable.
****Example
name, age. mobile Number

                                        ****Indentation****

Indent two spaces when beginning a new block.
Open braces ("{") do not start a new line.
Close braces ("}") do start a new line, and are indented with the code they close.
Comments line up with the block they comment.
****Example
for (int i=0; i < args.length; i = i + 1) {
  vals.insertElementAt(new Float (args[i]), i);
  // Transmogrify is incremental and more efficient inside the loop.
  vals.transmogrify();
}

                                ****Class, Package, and Method Naming and Capitalization****

Classes begin with a capital letter.
Packages are all lower case.
Methods begin with a lower case letter.
Multi-word identifiers are internally capitalized in methods (CamelCase).

                                        ****Program Modules****

Lines of code should be kept short, generally less than 80 or 100 characters wide.
Each public class is contained in a separate file.
Each file has the name of the public class contained within it.
Avoid the use of the default package.