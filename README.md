# Python-14
Write a python program to find the 2nd largest number from the list of the numbers entered through keyboard.
a=[]
n=int(input("Enter the number of elements:"))
for i in range(1,n+1):
    b=int(input("Enter element:"))
    a.append(b)
a.sort()
print("Second largest element is :",a[n-2])
Output
Enter the number of elements:70Enter the number of elements:21
Enter element:12
Traceback (most recent call last):
  File "C:/Python3.14/python programs.py", line 5, in <module>
    a.aapend(b)
AttributeError: 'list' object has no attribute 'aapend'. Did you mean: 'append'?

