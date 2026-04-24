Experiment -8:

**CODE:**

\#Write a python program to accept elements in the form of a tuple and display their sum and average

num=eval(input("Enter elements in (): "))

sum=0

n=len(num)  #n is number of elements in the tuple

for i in range(n):  #repeat i from 0 to n-1

&nbsp;   sum+=num\[i] #add each element to sum

print('Sum of numbers: ',sum)   #display sum

print('Average of numbers: ',sum/n) #display average

**OUTPUT:**

**Enter elements in (): (11,22,33,44,55)**

**Sum of numbers:  165**

**Average of numbers:  33.0**

**====================================================================================================================================================================================================**

**CODE:**

\#Write a program to create tuple from lists and using range function

Lst=\[11,33,55]

Tp1=tuple(Lst)

print(Tp1)

Tp2= tuple(range(4,9,2))

print(Tp2)

**OUTPUT:**

(11, 33, 55)

(4, 6, 8)

**====================================================================================================================================================================================================**

**CODE:**

\#Write a program to perform slicing and basic operations on tuples

tup =(45,55,65,75,85)

print(tup\[0])

print(tup\[-5])

print(tup\[:])

print (tup\[1:4])

print(tup\[::2])

print(tup\[::-2])

print(tup\[-4:-1])

**OUTPUT:**

45

45

(45, 55, 65, 75, 85)

(55, 65, 75)

(45, 65, 85)

(85, 65, 45)

(55, 65, 75)

**====================================================================================================================================================================================================**

**CODE:**

\#Write a program to find the first occurence of an element in a tuple

str=input('Enter elements separated by commas:').split(',')

lst =\[int(num) for num in str]

tup = tuple(lst)

print('the tuple is:', tup)

ele = int(input('Enter an element to search:'))

try:

&nbsp;	pos= tup.index(ele)

&nbsp;	print('Element position no:', pos+1)

except ValueError:

&nbsp;	print('Element not found in tuple')

**OUTPUT:**

Enter elements separated by commas:11,22,33,44,55

the tuple is: (11, 22, 33, 44, 55)

Enter an element to search:6

Element not found in tuple



Enter elements separated by commas:11,22,33,44,55

the tuple is: (11, 22, 33, 44, 55)

Enter an element to search:55

Element position no: 5

**====================================================================================================================================================================================================CODE:**

\#Write a program to sort a tuple with nested tuples

emp = ((11, "Munni", 11000.90),(22, "Isuzu", 5500.75),(33, "Munna",54400.00),(44, "Lambda",6600.50))

print(sorted(emp))

print(sorted(emp, reverse= True))

print(sorted(emp, key=lambda x:x\[1]))

print(sorted(emp, key= lambda x: x\[2]))

**OUTPUT:**

\[(11, 'Munni', 11000.9), (22, 'Isuzu', 5500.75), (33, 'Munna', 54400.0), (44, 'Lambda', 6600.5)]

\[(44, 'Lambda', 6600.5), (33, 'Munna', 54400.0), (22, 'Isuzu', 5500.75), (11, 'Munni', 11000.9)]

\[(22, 'Isuzu', 5500.75), (44, 'Lambda', 6600.5), (33, 'Munna', 54400.0), (11, 'Munni', 11000.9)]

\[(22, 'Isuzu', 5500.75), (44, 'Lambda', 6600.5), (11, 'Munni', 11000.9), (33, 'Munna', 54400.0)]

**====================================================================================================================================================================================================**

**CODE:**

\#Write a program to insert a new element into a tuple of elements at a specified position

names=('Hrushi', 'Kesh', 'Kori','Hrushikesh')

print(names)

lst=\[input('Enter a new name')]

new= tuple(lst)

pos= int(input('Enter position no'))

names1= names\[0:pos-1]

names1= names1 + new

names = names1+names\[pos-1:]

print(names)

**OUTPUT:**

('Hrushi', 'Kesh', 'Kori', 'Hrushikesh')

Enter a new name Kori Hrushikesh

Enter position no2

('Hrushi', ' Kori Hrushikesh', 'Kesh', 'Kori', 'Hrushikesh')

**====================================================================================================================================================================================================**

**CODE:**

\#Write a program to modify or replace an existing element of a tuple with a new element

num =(11,22,33,44,55)

print(num)

lst=\[int(input('Enter a new element:'))]

new= tuple(lst)

pos = int(input('Enter Position no:'))

num1=num\[0:pos-1]

num1= num1+new

num = num1+num\[pos:]

print(num)

**OUTPUT:**

(11, 22, 33, 44, 55)

Enter a new element:66

Enter Position no:5

(11, 22, 33, 44, 66)

**====================================================================================================================================================================================================**

**CODE:**

\#Write a program to delete an element from a particular position in the tuple

num = (66,77,88,99,1010)

print(num)

pos = int(input('Enter position no:'))

num1= num\[0:pos-1]

num= num1 +num\[pos:]

print(num)

**OUTPUT:**

(66, 77, 88, 99, 1010)

Enter position no:4

(66, 77, 88, 1010)

**====================================================================================================================================================================================================**

