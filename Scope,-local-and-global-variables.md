## about scope, local and global variables  

### variables: a reminder  
**declaration**  
`int score;`  is a variable _declaration_, a statement which sets up a variable by defining a _name_ and identifying the _type_.  
**assignment**  
`score = 0;`  is a variable _assignment_ where a value is stored in the named variable.  

> Usually a variable must have been declared **before** using it in an assignment, otherwise an error (syntax error) will be reported by the compiler.

### scope and blocks  

**Block**  
Before understanding _scope_ first think about _blocks of code_ in a program. A block is a section of code with an explicit start and finish.  

    public void processData() {
      // sample method block in a java program
    }
Blocks are useful; they create a unit of code which handles a clearly defined action.  
Most programs, certainly real-world software, are made up of many blocks. This is called _modular programming_. A block might be a _loop_ or _if_ block or perhaps a _function_, a _procedure_, a _method_ or a "_main program_". Blocks can be nested, linked or simply grouped in a file.  

**Scope**  
_Scope_ is a property of a variable.  
Scope is a kind of rule that sets the limits to the zone of program code where a variable can be used (_accessed_) after it is declared.  
_Local variables_ and _global variables_ are important examples of how the scope property affects where a variable can be used in a program.  

### Local variable  
The scope of a local variable is perhaps the most simple to understand.  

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

`score` is a _local_ variable inside `processScore` method.  
`score` was _declared_ in the method an so is _in scope_ within the method, it can be accessed to assign a value or evaluate an expression.  
similarly `name` is a _local_ variable within the `processName` method. `score` is **not** in scope for `processName`, name is **not** in scope for `processScore`. A variable which is not in scope **cannot** be accessed in the block.  

### Global variable  
> Note: There is no global variable in java.  

Simply: the scope of a global variable is the _entire program_, each and every block. There is no block where the variable cannot be accessed.  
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
A java class can have variables declared inside the class but outside any method.  
The scope of an instance variable is the whole class, all methods within the class. It is not in scope for other classes.

### Scope scenarios  

> variables with the same name  

    public class SCOPEDEMO {  
      int score = 5000;                           // instance variable

      public void methodB() {  
        int score = 200;                          // local variable
        int bonus = 50;  
        score = score + bonus;                    // local score variable in scope
        System.out.println("Score B " + score);   // local score "over-rides" instance
      }  

      public void methodC() {  
        int bonus = 30;                           // local variable
        score = score + bonus;                    // score not local variable
        System.out.println("Score C " + score);   // instance variable score in scope
      }  
    }  

A _local_ variable with the **same** identifier can be used in **different** methods without interference since their scope is limited to relevant methods.  
An _instance_ variable can be accessed (in scope) in any method.  
> Where a local variable has the same name as an instance variable then the local variables takes precedence (importance) over the instance variable.  

**loop control variables**  

    for (int i=0; i<10; i++) {  
      System.out.println(Counting up.. : " + i);  
    }   
    for (int i=9; i>0; i--) {  
      System.out.println(Counting down.. : " + i);  
    }  

`i` can be used in **both** loops, the first _i_ is in scope for the _first_ loop only, a new second `i` is declared and in scope for the second loop.  

**nested loops**  

    for (int i=0; i<10; i++) {  
      for (int j=9; j>0; j--) {  
        System.out.println(Counting up.. : " + i);  
        System.out.println(Counting down.. : " + j);
      }  
    }  

A new local variable "j" is required within the second loop since "i" is still in scope as the loops are nested.
