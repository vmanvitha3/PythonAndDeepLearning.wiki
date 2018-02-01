1)	For any web application login, the user password needs to be validated against database rules. For My UMKC web application following are the criteria for a valid password:
a)	The password length should be in range 6-16 characters
b)	Should have at least one number
c)	Should have at least  one special character in [$@!*] 
d)	Should have at least  one lowercase and at least  one uppercase character
             Use loops to write a python program for the above scenario.

* I have used while loop to keep asking the user to enter password till he types a right one.
* I have used if conditions and regular expressions (imported re to use re.search) to search if password meets minimum requirements of having an uppercase, lowercase, numbers and special characters.

[[https://github.com/vmanvitha3/PythonAndDeepLearning/blob/master/Lab1/Documentation/Screenshots/1.JPG]]

2)	Write a Python function that accepts a sentence of words from the user and displays the following:

a)	Middle word
b)	Longest word in the sentence
c)	Reverse all the words in sentence 

* Once the user enters a string, it calls functions to find the longest word and middle word. It also calls a function to reverse each word of the string. In this I have used for loop to read each word in the string and if conditions to check.
* I have used split() method to split the string based on space and join() to ‘ ‘.join words together leaving space in between.

[[https://github.com/vmanvitha3/PythonAndDeepLearning/blob/master/Lab1/Documentation/Screenshots/2.JPG]]    
    
3)Given a list of n number, write a Python program to find triplets in the list which gives the sum of zero.
 
* I have defined a function to find triplets and have three loops where the first loop will loop from the first element and goes on and leaves last two elements. The second loop will start from the second element depending on the first loop and leaves the last element in the list. The last loop will depend on the second loop and ends at the last element. 
* We check if adding numbers from each loop will result in a zero if it does then it is a triplet else it doesn’t have one. It keeps looping for triplets till there are no numbers left.

[[https://github.com/vmanvitha3/PythonAndDeepLearning/blob/master/Lab1/Documentation/Screenshots/3.JPG]] 
        
4)Consider the following scenario. You have a list of students who are attending class “Python” and another list of students who are attending class “Web Application”.

Find the list of students who are attending both the classes. Also, find the list of students who are not common in both the classes. Print it.
* I have created two files which contain student names from Python and web application class.
* I store names from each file into a different list and call function which finds common students in both classes.
* I used loops and conditions to compare each student with list of students from other class. If student is found in both classes, then added their name to commonList else added to uncommonList and displayed results. 

[[https://github.com/vmanvitha3/PythonAndDeepLearning/blob/master/Lab1/Documentation/Screenshots/4.JPG]]

[[https://github.com/vmanvitha3/PythonAndDeepLearning/blob/master/Lab1/Documentation/Screenshots/4_1.JPG]]

