Experiment 5:

***Code:***

from numpy import\*

b=zeros((4,5),int)  #creates 2D array with 3 rows and 4 columns

print(b)

***Output:***

\[\[0 0 0 0 0]

&nbsp;\[0 0 0 0 0]

&nbsp;\[0 0 0 0 0]

&nbsp;\[0 0 0 0 0]]



***Code:***

from numpy import\*

a=ones((2,3),float) #creates 2D array with 3 rows and 4 columns

print(a)

***Output:***

\[\[1. 1. 1.]

&nbsp;\[1. 1. 1.]]

***Code:***

from numpy import\*

\#create a 2D  array with 3 rows and 3 columns

a=\[\[10,20,30],\[40,50,60],\[70,80,90]]

\#display only row

for i in range(len(a)):

&nbsp;   print(a\[i])

\#display element by element

for i in range(len(a)):

&nbsp;   for j in range(len(a\[i])):

&nbsp;       print(a\[i]\[j], end=' ')

***Output:***

\[10, 20, 30]

\[40, 50, 60]

\[70, 80, 90]

10 20 30 40 50 60 70 80 90 



***Code:***

from numpy import\*

\#create a 3D  array with 2x2x3

a=\[\[\[10,20,30],

&nbsp;   \[40,50,60]],

&nbsp;  \[\[70,80,90],

&nbsp;   \[100,110,120]]]

\#display element by element

for i in range(len(a)):

&nbsp;   for j in range(len(a\[i])):

&nbsp;       for k in range(len(a\[i]\[j])):

&nbsp;            print(a\[i]\[j]\[k], end='\\t')

&nbsp;       print()

&nbsp;   print()

***Output:***

10	20	30	

40	50	60	



70	80	90	

100	110	120



***Code:***

from numpy import\*

a=\[\[11,12,13],\[14,15,16],\[17,18,19]]

a=reshape(a,(3,3))

print(a)

a\[:,:]

print(a)

a\[:]

print(a)

a\[: :]

print(a)

***Output:***

\[\[11 12 13]

&nbsp;\[14 15 16]

&nbsp;\[17 18 19]]

\[\[11 12 13]

&nbsp;\[14 15 16]

&nbsp;\[17 18 19]]

\[\[11 12 13]

&nbsp;\[14 15 16]

&nbsp;\[17 18 19]]

\[\[11 12 13]

&nbsp;\[14 15 16]

&nbsp;\[17 18 19]]



