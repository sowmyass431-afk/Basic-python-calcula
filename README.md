# Basic-python-calcula
Basic calculator using Python
#we have idea to make a calculator that can build by option like def function and if and else and match case stetement and lop like for and while loopand 



try:
    a=int(input("Enter the first number:"))
    b=int(input("Enter the second number:"))
    p=input("Select operation:")
    match p:
      case "+":
        result = a+b
        print("The result is:",result)
      case "-":
        print("The result is:",a-b)
      case "*":
        print("The result is:",a*b)
      case "/":
        print("The result is:",a/b)
      case "**":
        print("The result is:",a*a)
        print("the result is :",b*b)
      case _:
        print("invalid operation correctly select the operation")
except Exception as e:
                
   print("invalid operation")        


        


