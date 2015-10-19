## about scope, local and global variables  

### variables: a reminder  
`int score;`  is a variable _declaration_, a statement which sets up a variable by defining a _name_ and identifying the _type_.  

`score = 0;`  is a variable _assignment_ where a value is stored in the named variable.  

Usually a variable must have been declared **before** using it in an assignment, otherwise an error (syntax error) will be reported by the compiler.

### scope and blocks  

**Block**  
Before understanding scope first about program blocks. A block is a section of code with an explicit start and finish.  

    public void processData() {
      // sample method block in a java program
    }
Blocks are useful; they create a unit of code which handles a clearly defined action, (this may be small or large scale).  
Most programs, certainly real-world software, are made up of many blocks. This is called modular programming. A block might be a loop or if block or perhaps a function, a procedure, a method or a "main program". Blocks can be nested, linked or simply grouped in a file.  

**Scope**  
Scope is a property of a variable.  
Scope is a kind of rule that sets the limits to where a variable can be used after it is declared.  
Local variables and global variables are important examples of how the scope property affects where a variable can be used in a program.  

### Local variable  
Perhaps the most simple to understand.  

    public void processScore() {  
      int score;  
      score = 0;  
      System.out.println("result is " + score);  
    }  
    public void processName() {  
      String name;  
      name = "George Boole";  
      System.out.println("Name is " + name);  
    }  

`score` is a _local_ variable inside processScore method.  
`score` was _declared_ in the method an so is _in scope_ within the method, it can be accessed to assign a value or evaluate an expression.  
similarly `name` is a _local_ variable within the processName method. `score` is **not** in scope for processName, name is **not** in scope for processScore. A variable which is not in scope **cannot** be accessed in the block.  

### Global variable  
> Note: There is no global variable in java.  

Simply: the scope of a global variable is the entire program, each and every block. There is no block where the variable cannot be accessed.  
In fact this **not** a good thing. Using global variables is considered to be bad programming.  

An example of a _problem_ with global variables: if the global variable is updated in several different blocks then the value may be unpredictable. This would be a problem in a large scale program where different teams were working on different program modules (sub-programs). It would be very easy for one team to update the value of a global variable which would cause problems for another team who also used the global variable.  


### Class (instance) variables in java  

    public class demo  
    {  
      int total = 0;                           // instance variable  

      public void methodA() {  
        int score = 100;                       // local variable  
        System.out.println("Score " + score);  // score in scope  
        System.out.println("Total " + total);  // total in scope  
      }  
    }  
