# SnakeWaterGunGamee
# it's a  type of game we played in our childhood

import random
'''
1 for water
-1 for snake
0 for gun 
'''

Computer = random.choice([1,-1,0])
youstr = input("enter what you do ")
GameDict = {"S":-1,"W":1,"G":0}
Reversegamedict = {v: k for k,v in  GameDict.items()}
you = GameDict[youstr]

#By now we have 2 numbers (varible), you and compter.

print(f"you chosse {Reversegamedict[you]}\n Computer chosse {Reversegamedict[Computer]}")

if Computer==you:
    print("draw")
elif Computer == 1 and you == 0:
    print("you losse")
elif Computer == 1 and you == -1:
    print("you win")
elif Computer == -1 and you == 0:
    print("you win")
elif Computer == -1 and you == 1:
    print("you losse")
elif Computer == 0 and you == 1:
    print("you win")
elif Computer == 0 and you == -1:
    print("you losse")
else:
    print("ERROR")
