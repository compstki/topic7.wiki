about sub-programs

Most programs are created by combining several blocks or modules.  
A sub-program is a section of code that is designed to handle one clearly defined sub-task as part of the overall program.  
The technique of making a program out of sub-programs is called modular design. Sometimes the term module is used instead of sub-program.  
Examples of sub-program code are
procedure
function
classes and class methods are examples of sub-programs from object oriented languages like java

A sub-program will have a name or identifier. Usually a sub-program must be defined. After a sub-program is defined it can be called (into action).  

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
    
        public void methodD() {                       // method D - definition  
          SAMPLECLASS myClass;  
          myClass = new SAMPLECLASS();  
          myClass.sampleMethod();  
        }      
    }  

Four methods (a type of sub-program) are defined. A method does not execute until it is called from another part of the program for example another sub-program.  
In this example methodA is acting a "main" program which calls the other sub-programs.
The output would be:
Hello from A  
Hello from C
Hello from B
Hello from A again
Hello from C

