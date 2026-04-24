Experiment 10 :

**CODE:**

\#Write a python program to define student class and create an object to it.

\#instance variables and instance method

class student:

&nbsp;   #this is a special method called constructor

&nbsp;   def \_\_init\_\_(self):

&nbsp;       self.name = 'Hrushikesh'

&nbsp;       self.age = 19

&nbsp;       self.marks = 826

\#this is an instance method

&nbsp;   def talk(self):

&nbsp;       print('Hi, I am', self.name)

&nbsp;       print('My age is ', self.age)

&nbsp;       print('My marks are', self.marks)

\#create an instance to student class

s1=student()

\#call the method using the instance

s1.talk()

**OUTPUT:**

Hi, I am Hrushikesh

My age is  19

My marks are 826

**====================================================================================================================================================================================================**

**CODE:**

\#Write python programs to create  student class with a constructor having more than one parameter

\#instance vars and instance method

class Student:

&nbsp;   #this is constructor

&nbsp;   def \_\_init\_\_(self,n='',m=0):

&nbsp;       self.name = n

&nbsp;       self.marks =m

&nbsp;   #this is an instance method

&nbsp;   def display(self):

&nbsp;       print('Hi', self.name)

&nbsp;       print('Your marks', self.marks)

\#constructor is called withour any arguments

s=Student()

s.display()

print('---------------')

\#constructor is called withour any arguments

s1=Student('Hrushikesh Roy',900)

s1.display()

print('---------------')

**OUTPUT:**

Hi 

Your marks 0

---------------

Hi Hrushikesh Roy

Your marks 900

---------------

**====================================================================================================================================================================================================**

**CODE:**

\#Write a python program to understand instance variables

\#program 3 instance vars example

class Sample:

&nbsp;   #this is constructor

&nbsp;   def \_\_init\_\_(self):

&nbsp;       self.x= 10

&nbsp;   #this is an instance method

&nbsp;   def modify(self):

&nbsp;       self.x+=1

\#create 2 instances

s1=Sample()

s2=Sample()

print('x in s1 =', s1.x)

print('x in s2= ', s2.x)

\#modify x in s1

s1.modify()

print('x in s1= ', s1.x)

print('x in s2= ', s2.x)

**OUTPUT:**

x in s1 = 10

x in s2=  10

x in s1=  11

x in s2=  10

**====================================================================================================================================================================================================**

**CODE:**

\#Write a python program to understand class variables or static variables

\#class vars or static vars example

class Sample:

&nbsp;   #this is a class var

&nbsp;   x= 10

&nbsp;   #this is a class method.

&nbsp;   @classmethod

&nbsp;   def modify(cls):

&nbsp;       cls.x+=1

\#create 2 instances

s1=Sample()

s2=Sample()

print('x in s1 =', s1.x)

print('x in s2= ', s2.x)

\#modify x in s1

s1.modify()

print('x in s1= ', s1.x)

print('x in s2= ', s2.x)

**OUTPUT:**

x in s1 = 10

x in s2=  10

x in s1=  11

x in s2=  11

**====================================================================================================================================================================================================**

**CODE:**

\#Write a python program using a student class with instance methods to process the data of several students.

\#instance methods to process data of the objects

class Student:

&nbsp;   #this is constructor

&nbsp;   def \_\_init\_\_(self,n='',m=0):

&nbsp;       self.name= n

&nbsp;       self.marks=m

&nbsp;   #this is an instance method

&nbsp;   def display(self):

&nbsp;       print('Hi',self.name)

&nbsp;       print('Your marks',self.marks)

&nbsp;   #to calculate grades based on marks

&nbsp;   def calculate(self):

&nbsp;       if(self.marks>=600):

&nbsp;           print('You got first grade')

&nbsp;       elif(self.marks>=500):

&nbsp;           print('you got second grade')

&nbsp;       elif(self.marks>=350):

&nbsp;           print('you got third grade')

&nbsp;       else:

&nbsp;           print('You are failed')

\#create iinstances with some data from keyboard

n=int(input('How many students?'))

i=0

while(i<n):

&nbsp;   name=input('Enter name: ')

&nbsp;   marks=int(input('Enter marks: '))

&nbsp;   #create student class instance and store data

&nbsp;   s=Student(name,marks)

&nbsp;   s.display()

&nbsp;   s.calculate()

&nbsp;   i+=1

&nbsp;   print('----------------------------')

**OUTPUT:**

How many students?3

Enter name: Hrushikesh

Enter marks: 396

Hi Hrushikesh

Your marks 396

you got third grade

----------------------------

Enter name: D mello

Enter marks: 370

Hi D mello

Your marks 370

you got third grade

----------------------------

Enter name: D cunna

Enter marks: 368

Hi D cunna

Your marks 368

you got third grade

----------------------------

**====================================================================================================================================================================================================**

**CODE:**

\#Write a python program to process the data of several students

\#instance methods to process data of the objects

class Student:

&nbsp;   #mutator method

&nbsp;   def setName(self,name):

&nbsp;       self.name= name

&nbsp;   #accessor method

&nbsp;   def getName(self):

&nbsp;       return self.name

&nbsp;   #mutator method

&nbsp;   def setMarks(self,marks):

&nbsp;       self.marks=marks

&nbsp;   # accessor method

&nbsp;   def getMarks(self):

&nbsp;       return self.marks

\#create instances with some data from keyboard

n=int(input('How many students?'))

i=0

while(i<n):

&nbsp;   #create student class instance

&nbsp;   s=Student()

&nbsp;   name=input('Enter name: ')

&nbsp;   s.setName(name)

&nbsp;   marks=int(input('Enter marks: '))

&nbsp;   s.setMarks(marks)

&nbsp;   #retrieve data from student class insatnce

&nbsp;   print('Hi',s.getName())

&nbsp;   print('Your marks',s.getMarks())

&nbsp;   i+=1

&nbsp;   print('----------------------------')

**OUTPUT:**

How many students?3

Enter name: Hrushikesh

Enter marks: 163

Hi Hrushikesh

Your marks 163

----------------------------

Enter name: Dhruv

Enter marks: 168

Hi Dhruv

Your marks 168

----------------------------

Enter name: Dhiraj

Enter marks: 186

Hi Dhiraj

Your marks 186

----------------------------

**====================================================================================================================================================================================================**

**CODE:**

\#Write a python program to use class method to handle the common feature of all the instances of Bird class

\#understanding class methods

class Bird:

&nbsp;   #this is a class var

&nbsp;   wings=2

&nbsp;   #this is a class method

&nbsp;   @classmethod

&nbsp;   def fly(cls,name):

&nbsp;       print('{} flies with {} wings'.format(name,cls.wings))

&nbsp; #display information for 2 birds

Bird.fly('Eagle')

Bird.fly('Chicken')

**OUTPUT:**

sparrow flies with 2 wings

crow flies with 2 wings

**====================================================================================================================================================================================================**

**CODE:**

\#Write a  python program to  create a static method that calculates the square root value of a given number

import math

class Sample:

&nbsp;   @staticmethod

&nbsp;   def calculate(x):

&nbsp;       result=math.sqrt(x)

&nbsp;       return result

\#accept a number from keyboard

num=float(input('Enter a number :'))

\#call the static method and pass num

res=Sample.calculate(num)

print('The square root of {} is {:.2f}'.format(num,res))

**OUTPUT:**

Enter a number :16

The square root of 16.0 is 4.00

**====================================================================================================================================================================================================**



