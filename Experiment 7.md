#### **Experiment 7**



###### ***Code:***

###### \#Python program to create lists with different types of elements

###### \#create list with integers

###### num = \[10,20,30,40,50]

###### print('Total List=', num)

###### print('First = %d, Last = %d' % (num\[0], num\[4]))

###### \#create list with strings

###### names = \["Margao", "Colva", "Vasco", "Panjim"]

###### print('Total names', names)

###### print('First = %s, Last = %s' % (names\[0], names\[3]))

###### \#create a list with different elements

###### x = \[10,20,10.5,2.55, "Benaulim", "Anjuna"]

###### print('Total list=' ,x)

###### print('First  = %d, Last = %s' %(x\[0] , x\[5]))

###### ***Output:***

###### Total List= \[10, 20, 30, 40, 50]

###### First = 10, Last = 50

###### Total names \['Margao', 'Colva', 'Vasco', 'Panjim']

###### First = Margao, Last = Panjim

###### Total list= \[10, 20, 10.5, 2.55, 'Benaulim', 'Anjuna']

###### First  = 10, Last = Anjuna



================================================================================================================================================================================================================================

###### ***Code:***

###### \#Program 2:A python program to create list using range() function

###### \#creating lists using range() function

###### \#create a list with 0 to 9 consecutive integer numbers

###### list1=range(10)

###### for i in list1:	#display element by element

###### &nbsp;	print(i,',',end='')

###### print()	#throw cursor to next line

###### \#create list with integers from 5 to 9

###### list2=range(5,10)

###### for i in list2:

###### &nbsp;	print(i,',',end='')

###### print()

###### \#create a list with odd numbers from 5 to 9

###### list3=range(5,10,2)	#step size is 2

###### for i in list3:

###### &nbsp;	print(i,',',end='')



###### ***Output:***

0 ,1 ,2 ,3 ,4 ,5 ,6 ,7 ,8 ,9 ,

5 ,6 ,7 ,8 ,9 ,

5 ,7 ,9 ,

================================================================================================================================================================================================================================

###### ***Code:***

###### \#displaying list elements using while and for loops

###### list=\[11,22,33,44,55]

###### print('using while loop')

###### i=0

###### while i<len(list):	#repeat from 0 to length of list

###### &nbsp;	print(list\[i])

###### &nbsp;	i=i+1

###### print('using for loop')

###### for i in list:	#repeat for all elements

###### &nbsp;	print(i)

###### ***Output:***

###### using while loop

###### 11

###### 22

###### 33

###### 44

###### 55

###### using for loop

###### 11

###### 22

###### 33

###### 44

###### 55





================================================================================================================================================================================================================================

###### ***Code:***

###### \#displaying list elements in reverse order

###### days=\['Sunday','Monday','Tuesday','Wednesday','Thursday']

###### print('\\nIn reverse order: ')

###### i=len(days)-1	#i will be 4

###### while i>=0:

###### &nbsp;	print(days\[i])	#display from 4th to 0th elements

###### &nbsp;	i-=1

###### print('\\nIn reverse order: ')

###### i=-1	#days\[-1] represents last element

###### while i>=-len(days):	#display from -1th to -5th elements

###### &nbsp;	print(days\[i])

###### &nbsp;	i-=1



###### ***Output:***

###### In reverse order: 

###### Thursday

###### Wednesday

###### Tuesday

###### Monday

###### Sunday

###### 

###### In reverse order: 

###### Thursday

###### Wednesday

###### Tuesday

###### Monday

###### Sunday

================================================================================================================================================================================================================================

###### ***Code:***

###### \#A python program to use + operator on two lists to join them

###### x=\[30,40,50,60,70]

###### y=\[100,110,120]

###### print(x+y)	#concatenate x and y

###### 



###### ***Output:***

###### \[30, 40, 50, 60, 70, 100, 110, 120]

================================================================================================================================================================================================================================

###### ***Code:***

###### \#A python program to repeat the elements of a list

###### x=\[40,50,60,70,80,90]

###### print(x\*2)	#repeat the list x for 2 times



###### ***Output:***

###### \[40, 50, 60, 70, 80, 90, 40, 50, 60, 70, 80, 90]

================================================================================================================================================================================================================================



###### ***Code:***

###### \#python's list methods

###### num=\[10,20,30,40,50]

###### n=len(num)

###### print('Number of elements in num: ',n)

###### num.append(60)

###### print('num after appending 60: ',num)

###### num.insert(0,5)

###### print('num after inserting 5 at 0th position: ',num)

###### num1=num.copy()

###### print('Newly created list num1: ',num1)

###### num.extend(num1)

###### print('num after appending num1: ',num)

###### n=num.count(50)

###### print('Number of times 50 found in the list num: ',n)

###### num.remove(50)

###### print('num after removing 50: ',num)

###### num.pop()

###### print('num after removing ending element: ',num)

###### num.sort()

###### print('num after sorting: ',num)

###### num.reverse()

###### print('num after reversing: ',num)

###### num.clear()

###### print('num after removing all elements: ',num)



###### ***Output:***

###### Number of elements in num:  5

###### num after appending 60:  \[10, 20, 30, 40, 50, 60]

###### num after inserting 5 at 0th position:  \[5, 10, 20, 30, 40, 50, 60]

###### Newly created list num1:  \[5, 10, 20, 30, 40, 50, 60]

###### num after appending num1:  \[5, 10, 20, 30, 40, 50, 60, 5, 10, 20, 30, 40, 50, 60]

###### Number of times 50 found in the list num:  2

###### num after removing 50:  \[5, 10, 20, 30, 40, 60, 5, 10, 20, 30, 40, 50, 60]

###### num after removing ending element:  \[5, 10, 20, 30, 40, 60, 5, 10, 20, 30, 40, 50]

###### num after sorting:  \[5, 5, 10, 10, 20, 20, 30, 30, 40, 40, 50, 60]

###### num after reversing:  \[60, 50, 40, 40, 30, 30, 20, 20, 10, 10, 5, 5]

###### num after removing all elements:  \[]

================================================================================================================================================================================================================================



###### ***Code:***

###### \#finding biggest and smallest numbers in a list of numbers

###### x=\[] #take an empty list

###### print('How many elements?',end='')

###### n=int(input())  #accept input into n

###### for i in range(n):  #repeat for n times

###### &nbsp;   print('Enter element: ',end='')

###### &nbsp;   x.append(int(input()))  #add the element to the list x

###### print('The list is: ',x)    #display the list

###### big=x\[0]    #initially 0th element becomes maximum and minimum

###### small=x\[0]

###### for i in range(1,n):    #repeat from 1 to n-1 elements

###### &nbsp;   if x\[i]>big:big=x\[i]    #if any other element is >big,take it as big

###### &nbsp;   if x\[i]<small:small=x\[i]    #if any other element is <small>,take it as small

###### print('Maximum is :',big)   #display max and min elements

###### print('Minimum is : ',small)



###### ***Output:***

###### How many elements?4

###### Enter element: 23

###### Enter element: 45

###### Enter element: 62

###### Enter element: 58

###### The list is:  \[23, 45, 62, 58]

###### Maximum is : 62

###### Minimum is :  23

================================================================================================================================================================================================================================



###### ***Code:***

###### \#create a list using bubble sort technique

###### \#create an empty list to store integers

###### x=\[]

###### \#store elements into the list x

###### print('How many elements?',end='')

###### n=int(input())#accept input into n

###### for i in range(n):  #repeat for n times

###### &nbsp;   print('Enter element: ',end='')

###### &nbsp;   x.append(int(input())) #add the element to the list x

###### print('original list: ',x)

###### \#bubble sort

###### flag=False  #when swapping is done, flag becomes True

###### for i in range(n-1):    #i is from 0 to n-1

###### &nbsp;   for j in range(n-1-i):  #j is from 0 to one element lesser than i

###### &nbsp;       if x\[j]>x\[j+1]: #if 1st element is bigger than the 2nd one

###### &nbsp;           t=x\[j]  #swap j and j+1 elements

###### &nbsp;           x\[j] =x\[j+1]

###### &nbsp;           x\[j+1]=t

###### &nbsp;           flag=True   #swapping done,hence flag is True

###### &nbsp;   if flag==False: #no swapping means list is in sorted order

###### &nbsp;           break   #come out of inner loop

###### &nbsp;   else:

###### &nbsp;       flag=False  #assign initial value to flag

###### print('sorted list',x)



###### ***Output:***

###### How many elements?4

###### Enter element: 56

###### Enter element: 32

###### Enter element: 89

###### Enter element: 12

###### original list:  \[56, 32, 89, 12]

###### sorted list \[12, 32, 56, 89]

================================================================================================================================================================================================================================















