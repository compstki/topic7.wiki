## about functions  

A _function_ is a sub-program that returns a _result_.  
The result value returned is then used to evaluate an expression, so a _function call_ appears in the code where a _value_ might appear:  

    System.println("Hello");           // print a text value (literal)
    System.println("Hello".length());  // function returns "5" for printing    

    total = total + price;             // assign a calculation using variables 
    total = total + Math.round(price); // function returns rounded price for adding    

A _pre-defined_ function is a ready-made or built-in sub-program.
A _user-defined_ function is custom made by a programmer, eg if there is no suitable pre-defined function.  

> Of course the programmer is not really a user! A better name might be: _programmer-defined function_.

### pre-defined functions
There are many pre-defined functions. They are pre-designed, pre-compiled and pre-tested. A programmer just has to use them, they are like a toolbox of gadgets that process data for you.  
You can get an idea of how many there are by visiting the [official reference page](https://docs.oracle.com/javase/8/docs/api/index.html) for java libraries.

> Here are some examples for numbers and text.  

**pre-defined functions for numbers**  

    public void preDefFunctionsA() {    
        float myValue = -3.7f;                // declare and store a value    
        int newValue = (int) myValue;         // "cast" to an integer
        int nextValue = Math.abs(newValue);   // return absolute value
        System.out.println(myValue);          // shows:  -3.7
        System.out.println(newValue);         // shows: -3
        System.out.println(nextValue);        // shows: 3
    }

* `(int)` is used in java to _cast_ (force convert) to an integer, has the effect of rounding down.  
* `Math.abs` produces the _absolute_ value of a number, forces to positive, part of the `Math` library.  

**pre-defined functions for text**  

    public void preDefFunctionsB() {
        String myValue = "hippopotamus";
        String newValue = myValue.substring(0,4);
        String nextValue = myValue.substring(myValue.length()-3,myValue.length());
        String lastValue = myValue.substring(3,4);
        System.out.println(myValue);      // shows: hippopotamus
        System.out.println(newValue);     // shows: hipp          (first 4, 0-3)
        System.out.println(nextValue);    // shows:          mus  (last 3, 9-11)
        System.out.println(lastValue);    // shoes:    p          (third only)
    }

* `substring` is used to create a section of text from a string  
* `myString.substring(start, end);` will return characters beginning at position `start` and finish at one position _before_ `end`.
* `length` returns the number of characters in a string, `"".length()` returns 0.  

## User-defined functions

If there are no suitable pre-defined functions, a programmer can make their own.  
A function must be _defined_ before it can be used.  
The definitions has:  
* a function _name_ or identifier  
* a _type_  
* some code to handle the data and produce a result  
* a `return` to "send back" the _result_.  

Functions can be made for any purpose, _input validation_ is often a useful task for functions in higher courses.  

    public int getValidInteger() {           // function definition includes the type: int
        int userInput = Integer.parseInt(JOptionPane.showInputDialog("Enter number"));
        while ((userInput < 1) || (userInput > 10)) {
            System.out.println("Input must be between 1 and 10");
            userInput = Integer.parseInt(JOptionPane.showInputDialog("Enter number"));
        }
        return userInput;
    }

    public void enterScore() {
        int score = getValidInteger();     // function call
        System.out.println("Score is : " + score);
    }

`getValidInteger` is an _integer_ function since it returns the local variable `userInput` which is an _integer_.  
The result value returned from the function is assigned to `score` which is also an _integer_, types must match.  

> The `int` keyword replaces the `void` keyword; this is a _function_ method rather than a _procedure_ method.  


    public String getValidName() {           // function definition
        String userInput = JOptionPane.showInputDialog("Enter name");
        while ((userInput.length() < 1) || (userInput.length() > 10)) {
            System.out.println("Length must be between 1 and 10");
            userInput = JOptionPane.showInputDialog("Enter name");
        }
        return userInput;
    }

    public void enterCustomer() {
        String customer = getValidName();     // function call
        System.out.println("Customer is : " + customer);
    }

`getValidName` is a _String_ function since it returns the local variable `userInput` which is a _String_.  
The result value returned from the function is assigned to `customer` which is also a _String_, types must match.  


## Using parameters with functions

In the `getValidInteger` function above, the range limit values are _fixed_. If a different number with other limits is needed than _another version_ of the function would be needed, this makes the program longer.  
Functions can be made more flexible by using _parameters_, data sent to the function when it is called.  

Example of a function using parameters: A sports club member must enter their age, height and weight with different ranges for valid values. A single validation function getValidRange can handle all three values by using parameters. When the function is called some values are transferred: a description of the data, the minimum limit and the maximum limit. This allows the function to adjust its operation to show the appropriate user prompts and check the relevant limits.

    public void enterHealthData() {
        int age = getValidRange("age", 17, 130);                    // first call
        int heightCM = getValidRange("height", 140, 200);           // second call
        int weightKG = getValidRange("weight", 40, 170);            // third call
        float BMI = (float) (weightKG * 10000) /(heightCM * heightCM);
        System.out.println("Age: " + age + "BMI: " + BMI);
    }
    
    public int getValidRange(String healthData, int lower, int upper) {
        int userInput = Integer.parseInt(JOptionPane.showInputDialog("Enter " + healthData));
        while ((userInput < lower) || (userInput > upper)) {
            System.out.println("Input must be between " + lower + " and " + upper);
            userInput = Integer.parseInt(JOptionPane.showInputDialog("Enter " + healthData));
        }
        return userInput;
    }  

**Function call with parameters**
`getValidRange("age", 17, 130);`
There are values between the brackets at the end of the function call, (the brackets are empty when there are no parameters to send).
These parameters are known as _actual parameters_, notice each call has _different_ actual parameters.
The _number_ and _type_ of the actual parameters must match the formal parameters in the function definition.

**Function definition with parameters**  
`public int getValidRange(String healthData, int lower, int upper)`  
The parameters which follow the function name in the _definition_ are known as the _formal parameters_. The formal parameters have a _name_ and a _type_, (they are really local variables belonging to the function). When the function is called the data from the actual parameters are copied (passed) to the formal parameters.  
These formal parameters / local variables are used in the body of the function to calculate the result which is then returned.  

### java "getter" functions

    public class ATHLETE {
      private int score = 0;
      public int getScore() {
        return score;
      }
    }  

    public class SPORTSCLUB {
      private ATHLETE member = new ATHLETE();
      public void clubDetails() {
        System.out.println(member.getScore());
      }
    }

A very common use for functions in java is "getter" functions. These simple sub-programs are used to "serve" data from one object to another.

### Function or procedure?  
* Functions (user-defined) and procedures are both a form of sub-program.
* Both are defined and then called.
* Both will contain some instructions.
* Only the function will have a return value.
* A procedure is simply a way of organising sets of steps into logical blocks, a function is a way of producing a result.
* A procedure call will normally appear as a line on its own.
* A function call will be part of an expression that uses a value.
* In some programming languages a procedure can use parameters passed by value to produce results similar to functions.