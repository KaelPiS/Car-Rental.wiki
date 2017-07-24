# What is "Func" <br>
Simply represent a method that can be passed as parameter without creating a custom delegate <br>
Take the form Func<T,..,TResult>: <br>
T: delegate signature, takes between 0 to 4 parameters <br>
TResult: return type, represent by the last parameter <br>
For example: Func<string, int> is equivalent to delegate: <br>
delegate int Example(string ar) <br>

# What is "Action" <br>
Similar to "Func" but have void return type <br>

# Definition <br>
Is an anonymous function to create delegates or expression tree <br>
By using lambda expression, you can write a function that can be passed as arguments or return the value of function call<br>
# Prototype <br>
Put the parameters on the left of lambda operator (=>) and put the expression or statement block on the right<br>
# Example: <br>
 x => sqr(x) <br>
This lambda expression take x as parameter and return the value of sqr(x) <br>


 
 