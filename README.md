# clacu
num1 = float(input("Your First no. : "))
calcu = input("Choose Your Oprator : ")
num2 = float(input("Your Second no. : "))

if calcu == "+":
    print((num1)+(num2))
elif calcu == "-":
    print((num1) - (num2))
elif calcu == "*":
    print((num1) * (num2))
elif calcu == "/":
    print((num1) / (num2))
else:
    print("Wrong Input")

