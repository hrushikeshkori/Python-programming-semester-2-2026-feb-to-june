Built-in datatypes in python :

1)Null datatype

2)Numeric datatype:

&nbsp;  1)int datatype:

&nbsp;  #code:

&nbsp;     #int datatype

&nbsp;      a=-57    #value 57 is stored into the left hand side variable a.

&nbsp;      print("int datatype a=", a)

&nbsp;  

&nbsp;    OUTPUT:

&nbsp;        int datatype a= -57

&nbsp;     

&nbsp;     2)float datatype:

&nbsp;   #code:

&nbsp;     #int datatype

&nbsp;       a=-57.66    #value 57.66 is stored into the left hand side variable a.

&nbsp;       print("int datatype a=", a)

&nbsp;  

&nbsp;     OUTPUT:

&nbsp;         int datatype a= -57.66

&nbsp;      

&nbsp;       2.1)scientific float datatype:

&nbsp;    #code:

&nbsp;        #scientific notation

&nbsp;          a=66.79e9    #value 66.79e9 is converted into the zeros of variable a.

&nbsp;               print("scientific notation a=", a)

&nbsp;

&nbsp;       OUTPUT:

&nbsp;      scientific notation a= 66790000000.0



&nbsp;      3)Complex Datatype:

&nbsp;          #code:

&nbsp;            #python program to add 2 complex numbers

&nbsp;            c1=5.5+5.9j

&nbsp;            c2=6.3-6.2j

&nbsp;            c3=c1+c2

&nbsp;            print("the sum of the 2 complex number is:",c3)



&nbsp;             #OUTPUT:

&nbsp;           the sum of the 2 complex number is: (11.8-0.2999999999999998j)

3)binary datatype

\#coversion of numbers

1)code:

\#int(x) is used to convert x into int type.

\#python program to convert x from int to float type.

x=13

print("conversion of x into type=",float(x))

op:

conversion of x into type= 13.0



2)Code:

\#int(x) is used to convert x into int type.

\#python program to convert x from float to int type.

x=13.36

print("conversion of x into type=", int(x))

op:

conversion of x into type= 13



3)code:

\#int(x) is used to convert x into int type.

\#python program to convert x from int to complex type.

x=13

print("conversion of x into type=", complex(x))

Op:

conversion of x into type= (13+0j)



4)Code:

\#int(x) is used to convert x into int type.

\#python program to convert x from int to complex type.

x=7

y=9

print("conversion of complex=", complex(x,y))

op:

conversion of complex= (7+9j)



5)Code:

\#int(x) is used to convert octal number into decimal type.

x=0o56   #x is the octal number

print("conversion of octal into decimal number=", int(x))

op:

conversion of octal into decimal number= 46



6)Code:

&nbsp; #int(x) is used to convert binary number into decimal type.

x=0B111000   #x is the binary number

print("conversion of binary into decimal number=", int(x))

op:

conversion of binary into decimal number= 56



7)Code:

\#int(x) is used to convert hexadecimal number into decimal type.

x=0x1c54   #x is the hexadecimal number

print("conversion of hexadecimal into decimal number=", int(x))

op:

conversion of hexadecimal into decimal number= 7252



8)Code:

\#int(x) is used to convert string into decimal type.

str="1ac2" #string str contains a hexadecimal number

x=int(str,16)   #hence base is 16.Convert str into int

print(x)

op:

6850



9)Code:

\#python program to convert number into different systems

a=66 #store 10 into a

b=bin(a)  #will convert into binary number system

print(b) #displays in binary format

b=oct(a)  #will convert into octal number system

print(b) #displays in octal format

b=hex(a)  #will convert into hexadecimal number system

print(b) #displays in hexadecimal format

op:

0b1000010

0o102

0x42





4)Boolean Datatype:

\#Code:

\#python program for bool datatype

a=80     #stores 80 into a

b=50

if(a>b):print('HRUSHIKESH')  #condition statement



op:

HRUSHIKESH



2)Code:

\#python program for bool datatype

a=80>50     #condition

print(a)

op:

True



3)Code:

\#python program for bool datatype

a=80<50     #condition

print(a)

op:

False



4)Code:

\#python program for bool datatype

print(True+True)



op:

2



5)Code:

\#python program for bool datatype

print(True+False)



op:

1



6)Code:

\#python program for bool datatype

print(False+False)



op:

0



# Sequences in python:

\#code:

\#python program to string datatypes inside triple double cores

str="""my name is Hrushikesh"""

print(str)



op:

my name is Hrushikesh



2)code:

\#python program to string datatypes inside triple double cores

str='''my name is Hrushikesh'''

print(str)



op:

my name is Hrushikesh





3)Code:

\#python program to string datatypes inside triple double cores

str='''my name is 'Hrushikesh' . I am from JUPITER '''

print(str)



op:

my name is 'Hrushikesh' . I am from JUPITER 



4)Code:

\#python program to string datatypes inside triple double cores

str='''my name is "Hrushikesh" . I am from JUPITER '''

print(str)



op:

my name is "Hrushikesh" . I am from JUPITER





# Slicing of the string:



\#code:

\#python program to use the slice operator

str='My name is Hrushikesh'

print(str)

print(str\[0])  #display 0th character from string str

print(str\[3:7])  #display 3rd to 6th character from string

print(str\[11:])  #display from 11th character till the end of the string str

print(str\[-1])   #display 1st character from end of the string s



op:

My name is Hrushikesh

M

name

Hrushikesh

h



# REPETITION OPERATOR:



\#Code:

\#python program to use the slice operator

str='Hrushikesh '

print(str) #displays the string

print(str\*5)  #displays into 5 times

print(str\*3)  #displays into 4 times



op:

Hrushikesh 

Hrushikesh Hrushikesh Hrushikesh Hrushikesh Hrushikesh 

Hrushikesh Hrushikesh Hrushikesh 



5)Bytes Datatype:

\#Code

\#python program to use the bytes Datatypes

r= \[20,40,60,90] #list of bytes numbers

x=bytes(r)    #converts list into bytes array

print(x\[2])   #display 3rd element



op:

60



2)code:

\#python program to use the bytes Datatypes

r= \[20,40,60,90] #list of bytes numbers

x=bytes(r)    #converts list into bytes array

for i in x: print(i)   #retrieves and display all the  elements

op:

20

40

60

90



