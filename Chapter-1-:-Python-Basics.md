## Entering Expressions into the Interactive Shell

* Interactive shell is run by launching IDLE.
* A window with the >>> prompt should appear; that’s the interactive shell.

![image](https://user-images.githubusercontent.com/64583838/183686522-14d8bd27-ec11-4d80-9291-bdf3352331fa.png)

* In Python, 2 + 2 is called an expression, which is the most basic kind of programming instruction in the language. Expressions consist of values
(such as 2) and operators (such as +), and they can always evaluate (that is, reduce) down to a single value, 4.
* A single value with no operators is also considered an expression, though
it evaluates only to itself,

![image](https://user-images.githubusercontent.com/64583838/183687323-9cd7cec8-d86a-4c1d-ab8c-7543e3f8af1a.png)

* The order of operations (also called precedence) of Python math operators is similar to that of mathematics. The ** operator is evaluated first;
the *, /, //, and % operators are evaluated next, from left to right; and the + and - operators are evaluated last (also from left to right). You can use parentheses to override the usual precedence if you need to.

![image](https://user-images.githubusercontent.com/64583838/183688904-fdc0f95a-a8b6-41a0-9193-3973116fc520.png)

## The Integer, Floating-Point, and String Data Types

* A data type is a category for values, and every value belongs to exactly one data type.
* The integer (or int) data type indicates values that are whole numbers. Numbers with a decimal point, such as 3.14, are called floating-point numbers (or floats).

![image](https://user-images.githubusercontent.com/64583838/183689927-ffc9ef88-a9a1-4067-a906-4ad234293736.png)

* Python programs can also have text values called strings. Always surround your string in single quote (') characters (as in 'Hello' or 'Goodbye cruel world!') so Python knows where the string begins and ends. You can even have a string with no characters in it, '', called a blank string.
* If you ever see the error message SyntaxError: EOL while scanning string literal, you probably forgot the final single quote character at the end of the string, such as in this example:

![image](https://user-images.githubusercontent.com/64583838/183690505-11150005-abd4-49a2-9ba1-83eb2279a839.png)

## String Concatenation and Replication

* The meaning of an operator may change based on the data types of the values next to it. For example, + is the addition operator when it operates on two integers or floating-point values. However, when + is used on two string values, it joins the strings as the string concatenation operator. The expression evaluates down to a single, new string value that combines the text of the two strings.

![image](https://user-images.githubusercontent.com/64583838/183691300-449f5823-2d87-4ce0-85d0-583be79e4a62.png)

* However, if you try to use the + operator on a string and an integer value, Python will not know how to handle this, and it will display an error message.

![image](https://user-images.githubusercontent.com/64583838/183692017-3d88aefd-c4c3-49ab-8e99-adb0fce4319f.png)

* The error message Can't convert 'int' object to str implicitly means that Python thought you were trying to concatenate an integer to the string
'Alice'. Your code will have to explicitly convert the integer to a string, because Python cannot do this automatically.

* The * operator is used for multiplication when it operates on two integer or floating-point values. But when the * operator is used on one string
value and one integer value, it becomes the string replication operator.

![image](https://user-images.githubusercontent.com/64583838/183693213-43406e56-d6e4-4192-9326-0025dbdba5d6.png)

* The * operator can be used with only two numeric values (for multiplication) or one string value and one integer value (for string replication).
Otherwise, Python will just display an error message.

![image](https://user-images.githubusercontent.com/64583838/183693748-233e1cc2-c504-4479-8732-2f89c29c0f05.png)

![image](https://user-images.githubusercontent.com/64583838/183999098-d7e79473-c376-405e-a877-545731755417.png)

## Storing Values in Variables

* A variable is like a box in the computer’s memory where you can store a single value. If you want to use the result of an evaluated expression later in your program, you can save it inside a variable.

### Assignment Statements

* An assignment statement consists of a variable name, an equal sign (called the assignment operator), and the value to be stored.

![image](https://user-images.githubusercontent.com/64583838/184000923-0e9e8085-1ff8-4660-baa4-71755407ab8c.png)

* When a new value is assigned to a variable the old value is forgotten and this is called overwriting.

![image](https://user-images.githubusercontent.com/64583838/184001925-9b2834e3-91e6-4e38-85e0-9642f3054e6a.png)

![image](https://user-images.githubusercontent.com/64583838/184002011-09dd211b-72db-4de0-ab28-6f98e2ea6ec3.png)

### Variable Names

* You can name a variable anything as long as it obeys the following three rules:
   1. It can be only one word.
   2. It can use only letters, numbers, and the underscore (_) character.
   3. It can’t begin with a number.

![image](https://user-images.githubusercontent.com/64583838/184002471-54b7bba9-6cc8-44ed-bf2f-af39ef71f4ae.png)

* Variable names are case-sensitive, meaning that spam, SPAM, Spam, and sPaM are four different variables. It is a Python convention to start your variables with a lowercase letter.

## Your First Program

* Interactive shell is good for running Python instructions one at a time, but to write a entire program you need a File Editor or IDE like Visual Studio.

## Dissecting your program

### Comments

* The following line is called a comment.Python ignores comments, and you can use them to write notes or remind yourself what the code is trying to do. Any text for the rest of the line following a hash mark (#) is part of a comment.

![image](https://user-images.githubusercontent.com/64583838/184498669-16724f6c-0a34-438e-b54b-5791669e0547.png)

## The print() Function

* The print() function displays the string value inside the parentheses on the screen. The line print('Hello world!') means “Print out the text in the string 'Hello world!'.” When Python executes this line, you say that Python is calling the print() function and the string value is being passed to the function. A value that is passed to a function call is an argument. Notice that the quotes are not printed to the screen. They just mark where the string begins and ends; they are not part of the string value.

![image](https://user-images.githubusercontent.com/64583838/184498800-6c34c8b6-fee3-448b-91ac-28f372fd4e3d.png)

## The input() Function

* The input() function waits for the user to type some text on the keyboard and press enter. This function call evaluates to a string equal to the user’s text, and the previous line of code assigns the myName variable to this string value.

![image](https://user-images.githubusercontent.com/64583838/184498874-2b901f4e-1bfc-4906-9293-6fd933e47fed.png)

## Printing the User’s Name

* The following call to print() actually contains the expression 'It is good to meet you, ' + myName between the parentheses. Remember that expressions can always evaluate to a single value. If 'Al' is the value stored in myName on the previous line, then this expression evaluates
to 'It is good to meet you, Al'. This single string value is then passed to print(), which prints it on the screen.

![image](https://user-images.githubusercontent.com/64583838/184498926-fec03e03-2d6a-4578-8314-6333a54b09bc.png)

## The len() Function

* You can pass the len() function a string value (or a variable containing a string), and the function evaluates to the integer value of the number of characters in that string.

![image](https://user-images.githubusercontent.com/64583838/184498983-884279ad-fbc9-4cc6-bc73-d07a3d0ada0a.png)

## The str(), int(), and float() Functions

* If you want to concatenate an integer such as 29 with a string to pass to print(), you’ll need to get the value '29', which is the string form of 29. The str() function can be passed an integer value and will evaluate to a string value version of it, as follows:

![image](https://user-images.githubusercontent.com/64583838/184499084-964ad988-785d-43fa-81e1-a2377b8e7762.png)

* Because str(29) evaluates to '29', the expression 'I am ' + str(29) + ' years old.' evaluates to 'I am ' + '29' + ' years old.', which in turn
evaluates to 'I am 29 years old.'. This is the value that is passed to the print() function.
* The str() function is handy when you have an integer or float that you want to concatenate to a string. The int() function is also helpful if you
have a number as a string value that you want to use in some mathematics. For example, the input() function always returns a string, even if the user enters a number. Enter spam = input() into the interactive shell and enter 101 when it waits for your text.

![image](https://user-images.githubusercontent.com/64583838/184499163-a973b7a2-e8b4-49a5-9af6-7bc1db221ecb.png)

* The value stored inside spam isn’t the integer 101 but the string '101'. If you want to do math using the value in spam, use the int() function to get the integer form of spam and then store this as the new value in spam.

![image](https://user-images.githubusercontent.com/64583838/184499211-f1ce42ae-2cde-4091-9ca2-cd7ff808a0ca.png)

* Now you should be able to treat the spam variable as an integer instead of a string.











