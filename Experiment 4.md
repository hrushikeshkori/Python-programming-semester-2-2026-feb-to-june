Experiment 4:

**Code:**

**from  numpy import\***

**arr = array(\['a','b','c','d'])**

**print(arr)**



***Output:***

**\['a' 'b' 'c' 'd']**



**Code:**

\#python program to retrieve and display the elements of a numpy using indexing

from  numpy import\*

arr = array(\['Margao','benaulim','colva','panjim'])

print(arr)



***Output:***

\['Margao' 'benaulim' 'colva' 'panjim']



**Code:**

\#python program to create an array with 5 equal points using linspace() function

from  numpy import\*

\#divide 0 to 10 into 5 parts and take those points in the array

a=linspace(0,10,5)

print('a= ',a)



***Output:***

a=  \[ 0.   2.5  5.   7.5 10. ]



**Code:**

\#python program to create an array using logspace() function

from  numpy import\*

\#divide the range 10 power 1 to 10 power 4 to into 5 equal parts and take those points in the array

a=logspace(1,4,5)

\#find number of elements in a

n = len(a)

\#repeat from 0 to n-1 times

for i in range(n):

    print('%.1f' % a\[i], end=' ') #display 1 digit after the decimal point



***Output:***

10.0 56.2 316.2 1778.3 10000.0



**Code:**

\#python program to create an array with even number upto 10 using arange() function

from  numpy import\*

a=arange(2,11,2)

print(a)



***Output:***

\[ 2  4  6  8 10]



**Code:**

\#python program to create an array using zeros() and ones() functions

from  numpy import\*

a=zeros(5,int)

print(a)

b=ones(5)   #DEFAULT TYPE FLOAT

print(b)



***Output:***

\[0 0 0 0 0]

\[1. 1. 1. 1. 1.]



**Code:**

\#python program to perform the mathematical calculations on numpy array

from numpy import\*

\#create a numpy array using array() function

arr=array(\[10,20,30.5,-40,])

print("original array:", arr)

\#arithmetic operations on the elements of the array

print("After adding 5", arr+5)

print("After subtracting 5", arr-5)

print("After multiplying 5", arr\*5)

print("After dividing 5", arr/5)

print("After modulus 5", arr%5)



\#we can use arrays in expressions also

print("sin values", sin(arr))

print("cos values", cos(arr))

print("tan values", tan(arr))

print("Biggest element", max(arr))

print("smallest element", min(arr))

print("sum of all elements", sum(arr))

print("Average of all elements", mean(arr))



***Output:***

original array: \[ 10.   20.   30.5 -40. ]

After adding 5 \[ 15.   25.   35.5 -35. ]

After subtracting 5 \[  5.   15.   25.5 -45. ]

After multiplying 5 \[  50.   100.   152.5 -200. ]

After dividing 5 \[ 2.   4.   6.1 -8. ]

After modulus 5 \[0.  0.  0.5 0. ]

sin values \[-0.54402111  0.91294525 -0.79312724 -0.74511316]

cos values \[-0.83907153  0.40808206  0.60905598 -0.66693806]

tan values \[ 0.64836083  2.23716094 -1.30222389  1.11721493]

Biggest element 30.5

smallest element -40.0

sum of all elements 20.5

Average of all elements 5.125



**Code:**

\#python program to understand use of logical functions in arrays

from numpy import\*

a=array(\[1,2,3],int)

b=array(\[0,2,3],int)

c=logical\_and(a>0,a<4)

print(c)

c=logical\_or(b>=0,b==1)

print(c)

c=logical\_not(b)

print(c)





***Output:***

\[ True  True  True]

\[ True  True  True]

\[ True False False]



**Code:**



***Output:***



**Code:**

\#python program to understand use of logical functions in arrays

from numpy import\*

a=arange(1,6) #create a with elements 1 to 5

b=a.view()  #create a view of a and call it b

print('Original array:',a)

print('New array:',b)

b\[0]=99 #modify 0th element of b

print('After Modificaion: ')

print('Original Array:' ,a)

print('New Array:' ,b)

***Output:***

Original array: \[1 2 3 4 5]

New array: \[1 2 3 4 5]

After Modificaion: 

Original Array: \[99  2  3  4  5]

New Array: \[99  2  3  4  5]

**Code:**



***Output:***



**Code:**



***Output:***



**Code:**



***Output:***

