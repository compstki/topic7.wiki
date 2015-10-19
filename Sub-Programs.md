##about sub-programs

Most programs are created by combining several blocks or modules.    
A sub-program is a section of code that is designed to handle one clearly defined sub-task as part of the overall program.  
> The technique of making a program out of sub-programs is called **modular design**. Sometimes the term module is used instead of sub-program.  
> Sometimes there is a "_main_" program or special sub-program used to organise all other sub-programs.

Examples of sub-program types are  
* procedures: carry out actions to complete a subtask  
* functions: carry out actions to produce and return a result value   

> classes and class methods are examples of sub-programs from object oriented languages like java  

A sub-program will have a **name** or identifier. Usually a sub-program must be _defined_. After a sub-program is defined it can be _called_ (into action).  

_sample code_  

    public class SUBPROGRAMS    {  
    
        public void methodA() {                       // method A - definition  
          System.out.println("Hello from A");  
          methodB();                                  // method B - call  
          System.out.println("Hello from A again");  
          methodC();                                  // method C - call  
        }  

        public void methodB() {                       // method B - definition  
          methodC();                                  // method C - call  
          System.out.println("Hello from B");  
        }  

        public void methodC() {                       // method C - definition  
          System.out.println("Hello from C");  
        }      
    }  

Four methods (a type of sub-program) are defined. A method does not execute until it is called from another part of the program for example another sub-program.  
In this example methodA is acting a "main" program which calls the other sub-programs.
The output would be:
* Hello from A  
* Hello from C  
* Hello from B  
* Hello from A again  
* Hello from C  

**void**  
The `void` keyword in a java method means it is a _procedure_, there is no result produced by the instructions in the method.

### Calling methods in Object Oriented programs  

![two classes](https://github.com/compstki/images/blob/master/BlueJ___topic7_-_OOP_method_call.png)

    public class SUBPROGRAMS  {           // class with calling method  
    
        public void methodD() {           // method D - definition  
          SAMPLECLASS myClass;  
          myClass = new SAMPLECLASS();    // myClass is a SAMPLECLASS object  
          myClass.sampleMethod();         // call "sampleMethod" in "myClass"  
        }      
    }

    public class SAMPLECLASS  {  
        public void sampleMethod()  {  
          System.out.println("Hello from D");  
        }  
    }  

`methodD` creates an object of class `SAMPLECLASS` and names it `myClass`. `myClass` will contain the method `sampleMethod`. To call the method requires the object instance name `myClass` and also the method name: `sampleMethod`.