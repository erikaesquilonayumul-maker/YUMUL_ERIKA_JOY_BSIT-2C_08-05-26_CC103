# YUMUL_ERIKA_JOY_BSIT-2C_08-05-26_CC103

TODO A1:  
def greet(name):
return f"Hello, {name}!"
print(greet("Kai")) 
def add(a, b):
return a+b 
print(add(18+22)) 



TODO A2: 
def is_even(n):
return  n % 2==0
print (is_even(8), is_even(9)) 



 TODO A3: 
def printer():
    print("Hi")   

def returner():
    return "Hi"   

print("=== Testing printer() + '!' ===")
try:
    result1 = printer() + "!"   
    print(result1)
except TypeError as e:
    print(f"❌ ERROR: {e}")
    print("→ printer() returns None — cannot add '!' to None!")

print()
print("=== Testing returner() + '!' ===")
result2 = returner() + "!"      
print(result2)
