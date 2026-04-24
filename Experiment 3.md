Experiment 3:



**Code:**

numbers = \[11,22,33,44,55]

print('elements at index 2:', numbers\[2])

text = "Hrushikesh"

print(text\[-1])

print(text\[-2])

print(text\[-6])



***Output:***

***elements at index 2: 33***

***h***

***s***

***h***



**Code:**

text = 'Hrushikeh'

print("repeating the string 3 times:", text\*3)

numbers=\[1,2,3,4,5]

print("\\nRepeating the list 2 times:", numbers\*2)

str="Hrushikesh"

s=str\[8:10]\*3

print(s)

***Output:***

***repeating the string 3 times: HrushikehHrushikehHrushikeh***



***Repeating the list 2 times: \[1, 2, 3, 4, 5, 1, 2, 3, 4, 5]***

***shshsh***



**Code:**

number =-50

print("Absolute value:", abs(number))

print("Power (2^3):" , pow(3,4))

print("Rounded value of 5.678(2 decimals):", round(6.2354, 2))

***Output:***

***Absolute value: 50***

***Power (2^3): 81***

***Rounded value of 5.678(2 decimals): 6.24***



**#sequence function**

**print("SEQUENCE FUNC")**

**numbers = \[10,20,30,40,50]**

**print("lenght of list:", len(numbers)) #lenght\\**

**print("max value in list", max(numbers))**

**print("min value in list", min(numbers))**

**print("sum of all numbers in list", sum(numbers))**

**print("sorted list", sorted(numbers , reverse=True))**



**output**



**SEQUENCE FUNC**

**lenght of list: 5**

**max value in list 50**

**min value in list 10**

**sum of all numbers in list 150**

**sorted list \[50, 40, 30, 20, 10]**

**----------------------------------------------------------------------**

**#String function**

**text = "dwayne"**

**print("uppercase", text.upper())**

**print("lowercase", text.lower())**

**print("replaced text:", text.replace("dwayne","DMELLO"))**



**output**

**uppercase DWAYNE**

**lowercase dwayne**

**replaced text: DMELLO**

**=---------------------------------------------------------------------**

**#Conversion function**

**num\_str = "100"**

**float\_num= "5.67"**

**print("string to integer:", int(num\_str))**

**print("string to float:", float(float\_num))**

**text = "dwayne"**

**numbers = \[1,2,3,4,5,6]**

**print("list from string", list(text))**

**print("tuple from list", tuple(numbers))**



**output**

**string to integer: 100**

**string to float: 5.67**

**list from string \['d', 'w', 'a', 'y', 'n', 'e']**

**tuple from list (1, 2, 3, 4, 5, 6)**



**Code:**

\#logical and Comparison Function

print("\\nLOGICAL AND COMPARISON FUNCTIONS:" )

bool\_list =\[True ,False , True]

print("All the values are true?", all(bool\_list))

print("Is any value is true?", any(bool\_list))

***Output:***

***LOGICAL AND COMPARISON FUNCTIONS:***

***All the values are true? False***

***Is any value is true? True***



**Code:**

\#utility Functions

print("\\n UTILITY FUNCTIONS: \\n")

print("range  as a list:", list(range(1,6)))  #range()



***Output:***

***range  as a list: \[1, 2, 3, 4, 5]***





**Code:**

\# A python program to reverse a string

str= "Kori Hrushikesh"  #access every character using while loop

n = len(str)  # no of characters in string

i = 0   #i=0,1,2,...,n-1

while i<n:

    print(str\[i],end=' ')

    i+=1

print()  #put cursor on next line

    #access in reverse order

i=-1

while i>=-n:

    print(str\[i],end=" ")

    i-=1



print()   #put cursor on next line

\#access in reverse order using the negative index

i=1  #i=1,2,....n

n=len(str)  #no.of chars in  str

while i<=n:

    print(str\[-i], end=" ")

    i+=1



***Output:***

K o r i   H r u s h i k e s h

h s e k i h s u r H   i r o K

h s e k i h s u r H   i r o K



**Code:**

\# A python program to access each character of a string using for loop

str= "Hrushikesh"  #access every character using while loop

for i in str:

    print(i , end=" ")

print()   # put cursor in to next line

\#access in reverse order

for i in str\[::-1]:

    print(i,end=" ")



***Output:***

H r u s h i k e s h

h s e k i h s u r H



**Code:**

\# A python program to know what character entered by the user

\# to know nature of a character

str = input("Enter a character:")

ch = str\[0] # take only the 0th character into ch

\# test ch

if ch.isalnum():

    print("it is a alphabet or numeric character")

    if ch.isalpha():

        print("It is an alphabet")

        if ch.isupper():

            print("It is a Capital letter")

        else:

            print("it is a lowercase letter")

    else:

        print("it is an numeric digit")

elif ch.isspace():

    print("it is a space")

else:

    print("it is a special character")

 

***Output:***

1)Enter a character:4

it is a alphabet or numeric character

it is an numeric digit



2)Enter a character:A

it is a alphabet or numeric character

It is an alphabet

It is a Capital letter



3)Enter a character:a

it is a alphabet or numeric character

It is an alphabet

it is a lowercase letter



4)Enter a character:

it is a space



5)Enter a character:#

it is a special character



**Code:**

\#sorting a group of strings

\#take an empty array

str=\[]

\#accept how many strings

n=int(input("enter a string ??"))

\#append strings to str array

for i in range(n):

    print("enter a string:",end=" ")

    str.append(input())

    #sort the array

    #str.sort()

str1=sorted(str)

   #display the sorted array

print('sorted list: ')

for i in str1:

       print(i)

***Output:***

enter a string ??4

enter a string: Margao

enter a string: Colva

enter a string: Panjim

enter a string: Vasco

sorted list:

Colva

Margao

Panjim

Vasco



**Code:**

\#sorting a group of strings

\#take an empty array

str=\[]

\#accept how many strings

n=int(input("enter a string ??"))

\#append strings to str array

for i in range(n):

    print("enter a string:",end=" ")

    str.append(input())

 #ask for the string to search

s=input("enter a string to search :")

   #linear search

flag=False

for i in range(len(str)):

    if s == str\[i]:

        print('Found at : ',i+1)

        flag =True

if flag ==False:

    print("Not Found")



***Output:***

1)enter a string ??4

 enter a string: Margao

 enter a string: Colva

 enter a string: Benaulim

 enter a string: Betalbatim

 enter a string to search :Colva

 Found at :  2

2)enter a string ??4

enter a string: Colva

enter a string: Margao

enter a string: Verna

enter a string: Panjim

enter a string to search :Vasco

Not Found



**Code:**

\#A python program to find the length of a string without using len() function

str=input("enter an string: ")

i=0

for s in str:

    print(str\[i],end=" ")

    i+=1

print("\\n Number of characters:",i)



***Output:***

enter an string: Hrushikesh

H r u s h i k e s h

 Number of characters: 10



**Code:**

\#A python program to enter a substring in a string

str=input("enter an string: ")

sub = input("Enter a substring:")

n=int(input("enter at which position to enter a substring into a original string: "))

\#decrease n by 1 to insert in correct position

n-=1

\#to find the number of characters in str,sub

l1=len(str)

l2=len(sub)

\#take another string as a list

str1=\[]

\#append 0 to n-1 characters from str to str1

for i in range(n):

    str1.append(str\[i])

\#append substring to str1

for i in range(l2):

    str1.append(sub\[i])

\#Append the remaining characters from str to str1

for i in range(n,l1):

    str1.append(str\[i])

\#convert the individual characters of a list into the string

\#using join() method to empty string as seperator

str1=''.join(str1)

\#display the total string

print(str1)



***Output:***

enter an string: Hrushikesh

Enter a substring:Kori

enter at which position to enter a substring into a original string: 5

HrusKorihikesh



**Code:**





***Output:***



**Code:**



***Output:***



**Code:**



***Output:***



**Code:**



***Output:***



**Code:**



***Output:***

