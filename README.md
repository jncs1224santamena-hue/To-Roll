import random
import time
Q = True
Ri = ["Coffin", "Silk", "Vial", "Coin", "Cardboard", "Rock", "Paper", "Knife", "Apron" ]
Ep = ["Ruby", "Steak", "Durandal", "Mimic","Thronful Plants" ] 
Money = 0 
Inv = []
Lu = False
ra = ["Luck Potion"] 
Luck = False
Lc = 3

while Q  :
    if Luck :
        print("\33[32m You're lucky\33[0m")
        Lc -= 1
    if Lc <= 0 :
        Luck = False
        Lc = 3
        print("\33[32m Your luck is gone\33[0m")    
    Eps = random.randint (1,3) if not Luck else 1
    r = random.choice(ra) 
    Ma = random.randint(1,5) 
    Msa = random.randint(1,10)
    if Ma == 1 :
        Mc = input("The Junker has appeared, will you sell? y/n :").lower()
        if Mc == "y" :
            Si = input(f"Which one? \33[32m{Inv}\33[0m :").capitalize() 
            if Si in Inv :
                Inv.remove(Si) 
                Money += random.randint(5,50)
                print(f"You sold {Si} you now have {Money}$" )
            if Si in Inv and Si in Ep :
                Inv.remove(Si) 
                Money += random.randint(30,100)
                print(f" You sold {Si}, You now have {Money}$") 
        else :
            print("\33[34mMagical Circle teleports the merchant away\33[0m")        
    if Msa == 1 :
        Mca = input("A wandering merchant has appeared, buy a random item? Y/N :").lower()
        if Mca == "y" and Money >= 35 :
            Money -= 35
            print(f"You now have {Money}$ left")
            print(f"You got {r}" )  
            if r == "Luck Potion" :
                D = input("Drink? y/n :" ).lower()
                if D == "y" :
                    Luck = True
                else : 
                    Inv.append(r)
        elif Mca == "y" and Money < 35 :
            print("You're broke" )           
        else :
            print("The merchant fades away" ) 
            
    if Eps == 1 :      
        Epi = random.choice(Ep)
        print(f"You got \33[35m{Epi}!\33[0m ") 
        Inv.append(Epi)
        Rr = input(f"Roll again? y/n (press I for inventory) :").lower()
        if Rr == "i" :
            print(f"You have \33[32m{Inv}\33[0m ")
        if Rr =="n" :
            print("Bye Bye" )  
            break                   
                    
    Rim = random.choice(Ri)
    print(f"You got \33[31m{Rim}!\33[0m ") 
    Inv.append(Rim)
    Rr = input(f"Roll again? y/n (press I for inventory) :").lower()
    if Rr == "i" :
        print(f"You have \33[32m{Inv}\33[0m ")
    if Rr =="n" :
        print("Bye Bye" )  
        break
    
    
    
    
    import random
import time
Q = True
Ri = ["Coffin", "Silk", "Vial", "Coin", "Cardboard", "Rock", "Paper", "Knife", "Apron" ]
Ep = ["Ruby", "Steak", "Durandal", "Mimic","Thronful Plants" ] 
Money = 0 
Inv = []
Lu = False
ra = ["Luck Potion"] 
Luck = False
Lc = 3

while Q  :
    if Luck :
        print("\33[32m You're lucky\33[0m")
        Lc -= 1
    if Lc <= 0 :
        Luck = False
        Lc = 3
        print("\33[32m Your luck is gone\33[0m")    
    Eps = random.randint (1,3) if not Luck else 1
    r = random.choice(ra) 
    Ma = random.randint(1,5) 
    Msa = random.randint(1,10)
    if Ma == 1 :
        Mc = input("The Junker has appeared, will you sell? y/n :").lower()
        if Mc == "y" :
            Si = input(f"Which one? \33[32m{Inv}\33[0m :").capitalize() 
            if Si in Inv :
                Inv.remove(Si) 
                Money += random.randint(5,50)
                print(f"You sold {Si} you now have {Money}$" )
            if Si in Inv and Si in Ep :
                Inv.remove(Si) 
                Money += random.randint(30,100)
                print(f" You sold {Si}, You now have {Money}$") 
        else :
            print("\33[34mMagical Circle teleports the merchant away\33[0m")        
    if Msa == 1 :
        Mca = input("A wandering merchant has appeared, buy a random item? Y/N :").lower()
        if Mca == "y" and Money >= 35 :
            Money -= 35
            print(f"You now have {Money}$ left")
            print(f"You got {r}" )  
            if r == "Luck Potion" :
                D = input("Drink? y/n :" ).lower()
                if D == "y" :
                    Luck = True
                else : 
                    Inv.append(r)
        elif Mca == "y" and Money < 35 :
            print("You're broke" )           
        else :
            print("The merchant fades away" ) 
            
    if Eps == 1 :      
        Epi = random.choice(Ep)
        print(f"You got \33[35m{Epi}!\33[0m ") 
        Inv.append(Epi)
        Rr = input(f"Roll again? y/n (press I for inventory) :").lower()
        if Rr == "i" :
            print(f"You have \33[32m{Inv}\33[0m ")
        if Rr =="n" :
            print("Bye Bye" )  
            break                   
                    
    Rim = random.choice(Ri)
    print(f"You got \33[31m{Rim}!\33[0m ") 
    Inv.append(Rim)
    Rr = input(f"Roll again? y/n (press I for inventory) :").lower()
    if Rr == "i" :
        print(f"You have \33[32m{Inv}\33[0m ")
    if Rr =="n" :
        print("Bye Bye" )  
        break
    
    
    
    
    
