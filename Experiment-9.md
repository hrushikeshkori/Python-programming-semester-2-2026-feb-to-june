Experiment-9

**CODE:**

dict ={'Name':'Hrushikesh','Id':500,'Salary':963528.56}

\#access value by giving key

print('Name of employee =', dict\['Name'])

print('Id Number =' , dict\['Id'])

print('Salary =' , dict\['Salary'])

**OUTPUT:**

Name of employee = Hrushikesh

Id Number = 500

Salary = 963528.56

**====================================================================================================================================================================================================**

**CODE:**

\#A python program to modify the existing value of a key by assigning a new value.

dict ={'Name':'Chandra','Id':200,'Salary':9080.50}

n=len(dict)

print('No. of key-value pairs=',n)

dict\['Salary']=6532.89

print('Salary=',dict\['Salary'])

**OUTPUT:**

No. of key-value pairs= 3

Salary= 6532.89

**====================================================================================================================================================================================================**

**CODE:**

\#A python program to delete a key-value pair from the existing dictionary.

dict ={'Name':'Hrushikesh','Id':1000,'Salary':956324.50}

del dict\['Id']

print(dict)

**OUTPUT:**

{'Name': 'Hrushikesh', 'Salary': 956324.5}

**====================================================================================================================================================================================================**

**CODE:**

\#A python program to delete a key-value pair from the existing dictionary.

dict ={'Name':'Hrushikesh','Id':1000,'Salary':956324.50}

dict\['Dept']='CSE AI-ML'

print(dict)

**OUTPUT:**

{'Name': 'Hrushikesh', 'Id': 1000, 'Salary': 956324.5, 'Dept': 'CSE AI-ML'}

**====================================================================================================================================================================================================**

**CODE:**

\#A python program to  test whether a key is available in a dictionary.

dict ={'Name':'Chandra','Id':200,'Salary':9080.50}

n=len(dict)

print('Dept' in dict)   #check if dept is a key in dict

print(dict)

**OUTPUT:**

False

{'Name': 'Chandra', 'Id': 200, 'Salary': 9080.5}

**====================================================================================================================================================================================================**

**CODE:**

\#Write a python program to retrieve keys, values and key-value pairs from a dictionary

\#create a dictionary with employee details

dict ={'Name': 'Hrushikesh', 'Id': 200, 'Salary': 659832.50}

\#print entire dictionary

print(dict)

\#display only keys

print('Keys in dict =', dict.keys())

\#display only values

print('Values in dict =', dict.values())

print('Items in dict =', dict.items())

**OUTPUT:**

{'Name': 'Hrushikesh', 'Id': 200, 'Salary': 659832.5}

Keys in dict = dict\_keys(\['Name', 'Id', 'Salary'])

Values in dict = dict\_values(\['Hrushikesh', 200, 659832.5])

Items in dict = dict\_items(\[('Name', 'Hrushikesh'), ('Id', 200), ('Salary', 659832.5)])

**====================================================================================================================================================================================================**

**CODE:**

\#Write a python program to create a dictionary and find the sum of values.

\#center the dictionary entries from keyboard

dict=eval(input("Enter elements in {}: "))

\#find the sum of values

s=sum(dict.values())

print('sum of values in the dictionary: ',s)    #display sum

**OUTPUT:**

Enter elements in {}: {'A':50,'B':36,'C':45,'D':500}

sum of values in the dictionary:  631

**====================================================================================================================================================================================================**

**CODE:**

\#Write a python program to create a dictionary from keyboard and display the elements

x = {}

print('How many elements?', end='')

n= int(input())

for i in range(n):

 	print('Enter key: ', end ='')

 	k = input()

 	print('Enter its value:', end ='')

 	v = int(input())

 	x.update({k:v})

print('The dictionary is',x)

**OUTPUT:**

How many elements?4

Enter key: A

Enter its value:12

Enter key: B

Enter its value:13

Enter key: C

Enter its value:14

Enter key: D

Enter its value:15

The dictionary is {'A': 12, 'B': 13, 'C': 14, 'D': 15}

**====================================================================================================================================================================================================**

**CODE:**

\#Write a python program to create a dictionary with cricket players names and scores in a match. Retrieve the runs by entering the players names.

x={}

print('How many players?', end ='')

n= int(input())

for i in range(n):

 	print('Enter player name:',end ='')

 	k = input()

 	print('enter runs', end ='')

 	v = int(input())

 	x.update({k:v})

print('Players in this match')

\#display only players name

for pname in x.keys():

 	print(pname)

\#accept a player name from keyboard

print('Enter player name:',end ='')

name = input()

\#find the runs done by the player

runs = x.get(name, -1)

if(runs == -1):

 	print('Player not found')

else:

 	print('{} made runs {}.'.format(name, runs))

**OUTPUT:**

How many players?4

Enter player name:Ruturaj Gaikward

enter runs9

Enter player name:Sanju Samson

enter runs52

Enter player name:MS.Dhoni

enter runs100

Enter player name:Jadeja

enter runs156

Players in this match

Ruturaj Gaikward

Sanju Samson

MS.Dhoni

Jadeja

Enter player name:MS.Dhoni

MS.Dhoni made runs 100.

**====================================================================================================================================================================================================**

**CODE:**

\#Write a python program to show the usage of for loop to retrieve elements of dictionaries

colors= {'y':"Yellow", 'g': "Green", 'b' : "Blue", 'o': "orange"}

\#display only keys

for k in colors:

 	print(k)

\#items() method returns key and value pair into k,v

for k,v in colors.items():

 	print('Key = {} Value = {}'.format(k,v))



**OUTPUT:**

y

g

b

o

Key = y Value = Yellow

Key = g Value = Green

Key = b Value = Blue

Key = o Value = orange



**====================================================================================================================================================================================================**

**CODE:**

\#Write a  python program to find the number of occurrences of each letter in a string using  dictionary

\#take an empty dictionary

dict={}

str="Book"

\#store into dict each letter as key and its number of occurences as value

for x in str:

    dict\[x]=dict.get(x,0)+1

\#display key and value pairs of dict

for k,v in dict.items():

    print('Key={}\\t Its occurrences ={}'.format(k,v))

**OUTPUT:**

Key=B	 Its occurrences =1

Key=o	 Its occurrences =2

Key=k	 Its occurrences =1

**====================================================================================================================================================================================================**



