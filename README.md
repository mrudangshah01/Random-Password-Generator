import random
letters = ['A','B','C','D','E','F','G','H','I','J','K','L','M','N','O','P','Q','R','S','T','U','V','W','X','Y','Z','a','b','c','d','e','f','g','h','i','j','k','l','m','n','o','p','q','r','s','t','u','v','w','x','y','z']
numbers = ['0','1','2','3','4','5','6','7','8','9']
symobls = ['%','#','$','@','&','*']
n_letters=int(input("How many letters would you like?\n"))
n_numbers=int(input("How many numbers would you like?\n"))
n_symobls=int(input("How many symobls would you like?\n"))
password_list=""
for i in range(1,n_letters+1):
    char = random.choice(letters)
    password_list += char

for i in range(1,n_numbers+1):
    number = random.choice(numbers)
    password_list += number

for i in range(1,n_symobls+1):
    symobl = random.choice(symobls)
    password_list += symobl
    print(password_list)
