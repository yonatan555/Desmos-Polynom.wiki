#  
 ComplexFunction is a class is incliude it 3 fileds

function left

function right

opertion

## 
Their objects are look like:

ComplexFunction("plus",new Polynom("4x^2+3x"),new Polynom("4x"))

ComplexFunction("plus",new Polynom("4x^2+3x"),new ComplexFunction("plus",new Polynom("x"),new Polynom("x")))

ComplexFunction("plus",new Polynom("4x^2+7"),new Polynom("x^3+8x^2+7x+7x+1"))


and it can got a Polynom/monom functions for exmaple:

Polynom("12x^3+3x^2+3") 

Monom("4x^2")

and there are three mainly functions 

F(X) func - that compute the Y value in X point .

intialFromString is getting a new ComplexFunction , and intialize it based a string is got to fucntion.

and Equal function is decied if two diffrrent function/complex functions are the same.
