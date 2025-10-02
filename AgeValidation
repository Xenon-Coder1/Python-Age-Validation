# Global Variables
age = 0
x = False

def age_input():
    return int(input("How old are you?: ")) # Checks users age

def check():
    global age
    global x
    
    if 0 <= age <= 130: # Checks if age is between two valid values
        print("You have entered a correct age")
        x = True
        return x
    else:
        print("You're age must be wrong, try again.")
        

def main():
    global age
    global x
    
    age = age_input()

    while not x: # Only run while x is False
        check()
        if not x:
            age = age_input()
    
    print("Ran") # Ensure that the code has ran

if (__name__) == ("__main__"):
    main()
