expt 2:

**code:**

\#arithmetic Operator

a=23; b=12

print(a+b)

print(a-b)

print(a\*b)

print(a/b)

print(a//b)

print(a%b)

print(a\*\*b)

**op**

35

11

276

1.9166666666666667

1

11

21914624432020321



**code:**

\#Assignment = Operator

a=23; b=12

c=a+b

print(c)

**op**

35



**code:**

\#Assignment += Operator

x=25 ; y=32 ; z=6

z=z+x  #z=6+25

print(z)

z+=x   #z=25+20

print(z)

**op**

31

56



**code:**

\#Assignment -= Operator

x=25 ; y=32 ; z=6

z=z-x  #z=6-25

print(z)

z-=x   #z=25+20

print(z)

**op**

-19

-44



**code:**

\#Assignment \*= Operator

x=25 ; y=32 ; z=6

z=z\*x  #z=6+25

print(z)

z\*=x   #z=25\*20

print(z)

**op**

150

3750



**code:**

\#Assignment /= Operator

x=25 ; y=32 ; z=6

z=z/x  #z=6/25

print(z)

z/=x   #z=0.24/20

print(z)

**op**

0.24

0.0096



**code:**

\#Assignment %= Operator

x=25 ; y=32 ; z=6

z=z%x  #z=6%25

print(z)

z%=x   #z=6%20

print(z)

**op**

6

6



**code:**

\#Assignment \*\*= Operator

x=13 ; y=8 ; z=6

z=z\*\*y  #z=6\*\*8

print(z)

**op**

1679616



**code:**

\#logical Operator

x=100

y=200

print(x and y)

print(x or y)

print(not x)

**op**

200

100

False



**code:**

\#logical AND Operators

x=6 ; y=7; z=8

if(x<y and y<z):print('yes')

else:print('no')

**op**

yes

# Bitwise Operators

**code:**

**#Bitwise complement operator**

**x=56**

**print(~x)**

**op**

-57



**code:**

**#Bitwise AND operator**

**x=56;y=57**

**print(x\&y)**

**op**

56



**code:**

\#Bitwise OR operator

x=56;y=57

print(x|y)

**op**

**57**



**code:**

\#Bitwise XOR operator

x=56;y=57

print(x^y)

**op**

1



**code:**

\#Bitwise left shift operator

x=56

print(x<<2)

**op**

224



**code:**

\#Bitwise right shift operator

x=56

print(x>>2)

**op**

14



**code:**

\#Membership in operator

names=\["Kori","Hrushi","kesh"]

for name in names:

&nbsp;   print(name)

**op**

**Kori**

**Hrushi**

**kesh**



**code:**

\#Membership not in operator

\#not in operator working

list1=\[12,13,14,15,16]

string1 ="My name is Hrushikesh"

tuple1=(55,66,77,88)

print(15 not in list1)  #false

print("Hrushikesh" not in string1) #false

print(99 not in tuple1)   #true

**op**

False

False

True



**code:**

\# is Identity Operators

a=50  #assign the identifier a to object 50

b=50  #assign the identifier b to object 50

if(a is b):

&nbsp;   print("a is b have same identity")

else:

&nbsp;   print("a is b does not have samae identity")

**op**

a is b have same identity



**code:**

\# is not Identity Operators

a=\[3,4,5]

b=\[3,4,5]

c=a

\#using 'is not' to check 'a' and 'b' are not the same object

print(a is not b) #Output: True

\#using 'is not' to check 'a' and 'c' are not the same object

print(a is not c) #Output: False

**op**

True

False



**code:**

x = int(input("enter the number :"))

if x%2 == 0:

&nbsp;   print(x ,"is even number")

else:

&nbsp;   print(x ,"is odd number")

**op**

enter the number :9

9 is odd number



enter the number :4

4 is even number



**code:**

x = int(input("enter the number between 11 to 20:"))

if x==11: print('eleven')

elif x==12:print('twelve')

elif x==13:print('thirteen')

elif x==14:print('fourteen')

elif x==15:print('fifteen')

elif x==16:print('sixteen')

elif x==17:print('seventeen')

elif x==18:print('eighteen')

elif x==19:print('nineteen')

elif x==20:print('ten')

else :print('enter the number between 11 to 20')

**op**

enter the number between 11 to 20:15

fifteen



**code:**

x = 30

while x <= 40:

&nbsp;   print(x)

&nbsp;   x +=1

print("end")

**op**

30

31

32

33

34

35

36

37

38

39

40

end



**code:**

list= \[11,22,33,44,55]

sum = 0

for i in list:

&nbsp;   print(i)

&nbsp;   sum +=i

print('SUM = ', sum)

**op**

11

22

33

44

55

SUM =  165



**code:**

for i in range(1,9):

&nbsp;   for j in range  (1,i+1):

&nbsp;       print("\*", end='')

&nbsp;   print()

**op**

**\***

**\*\***

**\*\*\***

**\*\*\*\***

**\*\*\*\*\***

**\*\*\*\*\*\***

**\*\*\*\*\*\*\***

**\*\*\*\*\*\*\*\***



**code:**

group1=\[11,22,33,44,55,66]   #take a list of elements

search = int(input("enter a number to be search: "))

for element in group1:

&nbsp;   if search == element:

&nbsp;       print("element found in group 1")

&nbsp;       break

else:

&nbsp;   print("element not found in group1 ")

**op**

enter a number to be search: 55

element found in group 1



enter a number to be search: 88

element not found in group1 



**code:**

group1=\[11,22,33,44,55,66]   #take a list of elements

search = int(input("enter a number to be search: "))

for element in group1:

&nbsp;   if search == element:

&nbsp;       print("element found in group 1")



else:

&nbsp;   print("element not found in group1 ")  

&nbsp;   

&nbsp;   #if break is not there both the conditions will print (if  and else)

**op**

enter a number to be search: 44

element found in group 1

element not found in group1 



**code:**

max = int(input("upto what number ?"))

for num in range(2, max+1):

&nbsp;   for i in range(2, num):

&nbsp;       if (num % i == 0):

&nbsp;           break



&nbsp;   else:

&nbsp;       print(num)

**op**

upto what number ?13

2

3

5

7

11

13



**code:**

n = int(input("How many numbers in the series :"))

f1 = 0

f2 = 1

c = 2

if n ==1:

&nbsp;   print(f1)

elif n==2:

&nbsp;   print(f1, '\\n', f2, sep = '')

else:

&nbsp;   print(f1, '\\n' , f2, sep = '')

&nbsp;   while c<n:

&nbsp;       f = f1 +f2

&nbsp;       print(f)

&nbsp;       f1, f2 = f2 , f

&nbsp;       c += 1

**op**

How many numbers in the series :10

0

1

1

2

3

5

8

13

21

34





