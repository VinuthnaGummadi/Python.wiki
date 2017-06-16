# In Class Exercise 1

## 1. Difference between Python 2 and Python 3

a. print : 

In Python 2, print is treated as statement rather than a function. No need of parenthesis.

In Python 3, print is explicitly treated as function. Need of parenthesis otherwise it is a compilation error.

b. Integer Division:

In Python 2, numbers with decimals after division are treated as integers and this leads to problem when dividing. For example, if you type the expression 3 / 2 in Python 2 code, the result of the evaluation will be 1, not 1.5. This is because Python 2 assumes that you want the result of your division to be an integer, so it rounds the calculation down to the nearest whole number. In order to get the result 1.5, you would have to write 3.0 / 2.0 to tell Python that you want it to return a float, that is, to include digits after the decimal point in the result. 

In Python 3, evaluates 3 / 2 as 1.5 by default

c. List Comprehension Loop Variables: 

In Python 2, giving the variable that is iterated over in a list comprehension the same name as a global variable could lead to the value of the global variable being changed. 

In Python 3, this bug has been, so you can use a variable name you already used for the control variable in your list comprehension without worrying about it leaking out and messing with the values of the variables in the rest of your code.

## 2. Calculate Circumference of Circle:

![](https://github.com/VinuthnaGummadi/Python/blob/master/PhytonProject/ICE1/Documentation/1.JPG)

## 3. Display Reverse of a number:

![](https://github.com/VinuthnaGummadi/Python/blob/master/PhytonProject/ICE1/Documentation/2.JPG)
