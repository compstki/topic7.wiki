## about functions  

A _function_ is a sub-program that returns a _result_.  
The result value returned is then used to evaluate an expression, so a _function call_ appears in the code where a _value_ might appear:  

    System.println("Hello");    
    System.println("Hello".length());  // will return "5" for printing    
    total = total + price;    
    total = total + Math.round(price); // will return price rounded to nearest integer for adding    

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

* (int) is used in java to cast (force convert) to an integer, has the effect of rounding down.  
* Math.abs produces the absolute value of a number, forces to positive, uses Math library.  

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
** myString.substring(start, end); will return characters beginning at position start and finish at one position _before_ end.
* `length` returns the number of characters in a string, `"".length()` returns 0  

## User-defined functions

If there are no suitable pre-defined functions, a programmer can make their own.  
A function must be defined before it can be used.  
The definitions has:  
* a function name  
* a type  
* some code to handle the data and produce a result  
* a return to "send back" the result.  

Functions can be made for any purpose, input validation is often a useful task for functions in higher courses.  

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

In the getValidInteger function above, the range limit values are fixed. If a different number with other limits is needed than another version of the function would be needed, this makes the program longer.  
Functions can be made more flexible by using parameters, data sent to the function when it is called.  



    public void enterHealthData() {
        int age = getValidRange("age", 17, 130);
        int heightCM = getValidRange("Height", 140, 200);
        int weightKG = getValidRange("Weight", 40, 170);
        float BMI = (float) (weightKG * 10000) /(heightCM * heightCM);
        System.out.println("Age: " + age + "BMI: " + BMI);
    }
    
    public int getValidRange(String data, int lower, int upper) {
        int userInput = Integer.parseInt(JOptionPane.showInputDialog("Enter " + data));
        while ((userInput < lower) || (userInput > upper)) {
            System.out.println("Input must be between " + lower + " and " + upper);
            userInput = Integer.parseInt(JOptionPane.showInputDialog("Enter " + data));
        }
        return userInput;
    }  

### Function or procedure?  