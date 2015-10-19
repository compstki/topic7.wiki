## about functions  

A function is a sub-program that returns a _result_.
When a function is called the result is used to evaluate an expression.
A _pre-defined_ function is a ready-made or built-in sub-program.
A _user-defined_ function is custom made by a programmer, there is no suitable pre-defined function.

### pre-defined functions

**pre-defined functions for numbers**  

    public void preDefFunctionsA() {    
        float myValue = -3.7f;                // declare and store a value    
        int newValue = (int) myValue;         // "cast" to an integer
        int nextValue = Math.abs(newValue);   // return absolute value
        System.out.println(myValue);    
        System.out.println(newValue);    
        System.out.println(nextValue);    
    }

(int) is used in java to cast (force convert) to an integer, has the effect of rounding down
Math.abs produces the absolute value of a number, forces to positive, uses Math library

**pre-defined functions for text**  

    public void preDefFunctionsB() {
        String myValue = "hippopotamus";
        String newValue = myValue.substring(0,4);
        String nextValue = myValue.substring(myValue.length()-3,myValue.length());
        String lastValue = myValue.substring(3,4);
        System.out.println(myValue);
        System.out.println(newValue);
        System.out.println(nextValue);
        System.out.println(lastValue);
    }

`substring` is used to create a section of text from a string
`length` returns the number of characters in a string, `"".length()` returns 0

## User-defined functions

    public int getValidInteger() {
        int userInput = Integer.parseInt(JOptionPane.showInputDialog("Enter number"));
        while ((userInput < 1) || (userInput > 10)) {
            System.out.println("Input muxt be between 1 and 10");
            userInput = Integer.parseInt(JOptionPane.showInputDialog("Enter number"));
        }
        return userInput;
    }
    
        public String getValidName() {
        String userInput = JOptionPane.showInputDialog("Enter name");
        while ((userInput.length() < 1) || (userInput.length() > 10)) {
            System.out.println("Length must be between 1 and 10");
            userInput = JOptionPane.showInputDialog("Enter name");
        }
        return userInput;
    }


## Using parameters with functions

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