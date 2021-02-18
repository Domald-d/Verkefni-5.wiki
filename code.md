x = []
stafir = input("pick a letter that will remove words that start with it: ")
res = [] 
eytt = 0
orð4 = 0
if len(stafir) == 1:
  for i in range(10):
     orð = input("write 10 words: ")
     x.append(orð)
     if len(orð) == 4:
       orð4 += 1
       print(x)
       print("there are:",orð4,"words with only 4 letters")
       print()
       for i in range(1,len(x),2):
         x[i] = x[i][::-1]
         print(x)
         x.sort()
         print(x)
         for i, y in enumerate(x):
            if x[0] == stafir:
               res.append(i)

         for i in res:
            x.remove(i)
         print()
         print("there have been",eytt,"words removed")
         print()
         print("new list after removed words: ",x)
else: #
     print("you can only choose 1 letter to remove specific words not more or less than 1")
     print()