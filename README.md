# matrix-tasks
##import random
##def matrixcreate(n,m):
##  A=[]
##  for i in range(n):
##    A+=[[0]*m]
##    for j in range(m):
##      A[i][j] = random.randint(-10, 10)    ###matrix yaratma ve 0
##  return A
##n,m = map(int,input("n,m:").split(" "))
##
##
##print(matrixcreate(n,m))
##A = matrixcreate(n,m)
##for row in A:
##  for j in row:
##    print(end = "")
##  print(j)


##import random
##def matrixcreate(n,m):
##  A=[]
##  for i in range(n):
##    A+=[[0]*m]
##    for j in range(m):
##      A[i][j] = random.randint(10, 100)
##  return A
##n,m = map(int,input("n,m:").split(" "))
##A = matrixcreate(n,m)
##
##for row in A:
##  for j in row:
##    print(f"{j:4}",end = "")                ###task2 (a,b)
##  print()
##
####cem a  
##sum=0
##for row in A:
##  for x in row:
##    sum+=x
##print("elementlerin cemi=",sum)
##
###hasil b
##hasil=1
##for row in A:
##  for x in row:
##    hasil=hasil*abs(x)
##print("elementlerin hasili=",hasil)


##import random
##def matrixcreate(n,m):
##  A=[]
##  for i in range(n):
##    A+=[[0]*m]
##    for j in range(m):
##      A[i][j] = random.randint(10, 100)
##  return A
##n,m = map(int,input("n,m:").split(" "))
##A = matrixcreate(n,m)
##
##for row in A:
##  for j in row:
##    print(f"{j:4}",end = "")             ###task3 (a)  
##  print()
##
##max=A[0][0]
##row=0
##col=0
##for i in range(len(A)):
##  for j in range(len(A[i])):
##    if A[i][j]>max:
##      max=A[i][j]
##      row=i
##      col=j
##print("max:",max)
##print("max index=",row,col)
  



##e) SaÄŸ vÉ™ sol dioqanaldakÄ± elementlÉ™ri digÉ™r listlÉ™rÉ™ yÄ±ÄŸÄ±n,
#vÉ™ hÉ™r iki listin cÉ™mlÉ™rinin mÃ¼qayisÉ™sini 


##import random
##def matrixcreate(n,m):
##  A=[]
##  for i in range(n):
##    A+=[[0]*m]
##    for j in range(m):
##      A[i][j] = random.randint(1, 10)
##  return A
##n,m = map(int,input("n,m:").split(" "))  ###task1 (c)
##A = matrixcreate(n,m)
##
##for row in A:
##  for j in row:
##    print(f"{j:4}",end = "")
##  print()
##  
##hasil=1
##k=int(input("simvolu daxil edin="))
##for i in A[k]:
##  hasil*=i
##print(hasil)



##import random
##def matrixcreate(n,m):
##  A=[]
##  for i in range(n):
##    A+=[[0]*m]
##    for j in range(m):
##      A[i][j] = random.randint(10, 100)
##  return A
##n,m = map(int,input("n,m:").split(" "))
##A = matrixcreate(n,m)
##
##for row in A:
##  for j in row:
##    print(f"{j:4}",end = "")             ###task1 (d)  
##  print()
##
##min=A[0][0]
##row=0
##col=0
##for i in range(len(A)):
##  for j in range(len(A[i])):
##    if A[i][j]<min:
##      min=A[i][j]
##      col=j
##cem=0
##for i in range(len(A)):
##  cem+=A[i][col]
##print(cem)



##import random
##def matrixcreate(n,m):
##  A=[]
##  for i in range(n):
##    A+=[[0]*m]
##    for j in range(m):
##      A[i][j] = random.randint(10, 100)
##  return A
##n,m = map(int,input("n,m:").split(" "))
##A = matrixcreate(n,m)
##
##for row in A:
##  for j in row:
##    print(f"{j:4}",end = "")             ###task2 (a)  
##  print()
##
##
##import random
##def matrixcreate(n,m):
##  B=[]
##  for i in range(n):
##    B+=[[0]*m]
##    for j in range(m):
##      B[i][j] = random.randint(10, 100)
##  return A
##n,m = map(int,input("n,m:").split(" "))
##B = matrixcreate(n,m)
##
##for row in B:
##  for j in row:
##    print(f"{j:4}",end = "")             
##
##
##c=[]
##for i in A:
##  for i in B:
##    c+=A[i]+B[i]
##print(c)
##


##import random
##def matrixcreate(n,m):
##  A=[]
##  for i in range(n):
##    A+=[[0]*m]
##    for j in range(m):
##      A[i][j] = random.randint(10, 100)
##  return A
##n,m = map(int,input("n,m:").split(" "))
##A = matrixcreate(n,m)
##
##for row in A:
##  for j in row:
##    print(f"{j:4}",end = "")              print()
##
##yeni=[]
##for i in range(0,len(A)):
##  yeni+=A[0]
##  yeni+=A[len(
  





