Experiment 6

Code:

\#To display factorial of first 10 numbers and also calculate factorial values using recursion.

def factorial(n):

    """To find factorial of n"""

    if n==0:

        result=1

    else:

        result=n\*factorial(n-1)

    return result

\#find factorial values fro first 10 numbers

for i in range(1,7):

    print('Factorial of {} is {}'.format(i,factorial(i)))

Output:

Factorial of 1 is 1

Factorial of 2 is 2

Factorial of 3 is 6

Factorial of 4 is 24

Factorial of 5 is 120

Factorial of 6 is 720

***Code:***

To check if a given number is prime or not using functions.

def prime(n):

    x=1 #this will be 0 if not prime

    for i in range(2,n):    #divide n from 2 to n-1

        if n%i ==0: #if divisible by any number

            x=0 #take x as 0

            break

        else:

            x=1

    return x

\#test if number is prime or not

num=int(input('Enter a number: '))

\#check if num is prime or not

result=prime(num)

if result==1:

    print(num,'is prime')

else:

    print(num, 'is not prime')

***Output:***

Enter a number: 6

6 is not prime



Enter a number: 5

5 is prime

***Code:***

\#To return the results of addition, subtraction, multiplication and division.

def sum\_sub\_mul\_div(a,b):

    c=a+b

    d=a-b

    e=a\*b

    f=a/b

    return c,d,e,f

t=sum\_sub\_mul\_div(10,5)

print('the results are: ')

for i in t:

    print(i,end=',')

***Output:***

the results are:

15,5,50,2.0,

***Code:***

\# A python program to understand the positional arguments of a function

def attach(s1,s2):

    s3=s1+s2

    print('Total string: '+s3)

\#call attach() and pass 2 strings

attach('New','York')    #positional arguments

***Output:***

Total string: NewYork

***Code:***

def grocery(item,price):

    print('Item=%s'%item)

    print('Price=%.2f' % price)

\#call grocery() and pass 2 arguments

grocery(item='mirchi powder',price=60.75)    #keyword arguments

grocery(price=66.00,item='potato')    #keyword arguments

***Output:***

Item=mirchi powder

Price=60.75

Item=potato

Price=66.00



***Code:***

def grocery(item,price=80.00):

    print('Item=%s'%item)

    print('Price=%.2f' % price)

\#call grocery() and pass arguments

grocery(item='salt',price=60.75)    #pass 2 arguments

grocery(item='salt')    #default value for price is used

***Output:***

Item=salt

Price=60.75

Item=salt

Price=80.00



***Code:***

\# A python program to show variable length argument and its use

def add(farg,\*args):

    print('Formal argument=',farg)

    sum=0

    for i in args:

        sum+=i

    print('sum of all numbers=',(farg+sum))

\#call add() and pass arguments

add(15,20)

add(5,10,20,30)

***Output:***

Formal argument= 15

sum of all numbers= 35

Formal argument= 5

sum of all numbers= 65



***Code:***

\#A python program to understand keyword variable argument

def display(farg,\*\*kwargs):     #\*\*kwarg can take 0 or more values

&nbsp;   """to display given values"""

&nbsp;   print('Formal argument=',farg)

&nbsp;   for x,y in kwargs.items():      #items() will give pairs of items

&nbsp;       print('key={},value={}'.format(x,y))

\#pass 1 formal argument and 2 keyword arguments

display(5,rno=10)

print()

\#pass 1 formal argument and 4 keyword arguments

display(5,rno=10,name='Hrushikesh')

***Output:***

Formal argument= 5

key=rno,value=10



Formal argument= 5

key=rno,value=10

key=name,value=Hrushikesh



***Code:***

\#To accept a group of numbers and find their total average.

def calculate(lst):

&nbsp;   """To find total and average"""

&nbsp;   n=len(lst)

&nbsp;   sum=0

&nbsp;   for i in lst:

&nbsp;       sum+=i

&nbsp;       avg=sum/n

&nbsp;   return sum,avg

\#take a group of integers from keyword

print('Enter numbers separated by space: ')

lst=\[int(x) for x in input().split()]

\#call calculate and pass the list

x,y=calculate(lst)

print('Total: ',x)

print('Average: ',y)

***Output:***

Enter numbers separated by space: 

5 24 56 32 45 62

Total:  224

Average:  37.333333333333336



***Code:***

\#Solve Tower of Hanoi problem using recursive function.

def towers(n,a,c,b):

&nbsp;   if n==1:

&nbsp;       #if only 1 disk ,then move it from A to C

&nbsp;       print('Move disk %i from pole %s to pole %s' %(n,a,c))

&nbsp;   else:   #if more than 1 disk

&nbsp;       #move first n-1 disks from A to B using C as intermediate pole

&nbsp;       towers(n-1,a,b,c)

&nbsp;       #move remaining 1 disk from A to C

&nbsp;       print('Move disk %i from pole %s to pole %s' % (n, a, c))

&nbsp;       # move n-1 disks from B to C using A as intermediate pole

&nbsp;       towers(n - 1, b, c, a)

\#call the function

n=int(input('Enter number of disks: '))

\#we should change n disks from A to C using B as intermediate pole

towers(n, 'A', 'C', 'B')

***Output:***

Enter number of disks: 4

Move disk 1 from pole A to pole B

Move disk 2 from pole A to pole C

Move disk 1 from pole B to pole C

Move disk 3 from pole A to pole B

Move disk 1 from pole C to pole A

Move disk 2 from pole C to pole B

Move disk 1 from pole A to pole B

Move disk 4 from pole A to pole C

Move disk 1 from pole B to pole C

Move disk 2 from pole B to pole A

Move disk 1 from pole C to pole A

Move disk 3 from pole B to pole C

Move disk 1 from pole A to pole B

Move disk 2 from pole A to pole C

Move disk 1 from pole B to pole C



