# python-calculator-codsoft
A simple Calculator application developed using Python that performs basic mathematical operations like addition, subtraction, multiplication, and division. Developed as Task 2 of my Python Development Internship at CodSoft.
from tkinter import *
import math

root = Tk()
root.title("Scientific Calculator")
root.geometry("650x400")
root.configure(bg="blue")
root.resizable(False, False)

entry = Entry(root, font=("Arial", 22), justify="right")
entry.grid(row=0, column=0, columnspan=8, padx=10, pady=10)

def click(value):
    entry.insert(END, value)

def clear():
    entry.delete(0, END)

def calculate():
    try:
        result = eval(entry.get(), {"__builtins__": {}}, {})
        entry.delete(0, END)
        entry.insert(0, result)
    except:
        entry.delete(0, END)
        entry.insert(0, "Error")

def scientific(func):
    try:
        num = float(entry.get())
        result = func(num)
        entry.delete(0, END)
        entry.insert(0, result)
    except:
        entry.delete(0, END)
        entry.insert(0, "Error")

# Scientific Functions
functions = {
    "sqrt": math.sqrt,
    "sin": lambda x: math.sin(math.radians(x)),
    "cos": lambda x: math.cos(math.radians(x)),
    "tan": lambda x: math.tan(math.radians(x)),
    "sinh": math.sinh,
    "cosh": math.cosh,
    "tanh": math.tanh,
    "ln": math.log,
    "log": math.log10,
    "log2": math.log2,
    "x²": lambda x: x**2,
    "x³": lambda x: x**3,
    "10^x": lambda x: 10**x,
    "1/x": lambda x: 1/x,
    "abs": abs,
    "exp": math.exp,
    "fact": lambda x: math.factorial(int(x)),
    "pi": lambda x: math.pi,
    "e": lambda x: math.e,
    "Deg": math.degrees,
    "Rad": math.radians
}

buttons = [
    '7','8','9','/','sqrt','sin','cos','tan',
    '4','5','6','*','log','ln','log2','fact',
    '1','2','3','-','x²','x³','10^x','1/x',
    '0','.','=','+','pi','e','abs','exp',
    'sinh','cosh','tanh','Deg','Rad','(',')','C'
]

for i, value in enumerate(buttons):
    if value == '=':
        command = calculate
    elif value == 'C':
        command = clear
    elif value in functions:
        command = lambda v=value: scientific(functions[v])
    else:
        command = lambda v=value: click(v)

    Button(root, text=value, width=7, height=2,
           command=command).grid(
        row=i//8+1, column=i%8, padx=4, pady=4
    )

root.mainloop()

