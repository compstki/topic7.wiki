## about variables and scope  

### variables: a reminder  
`int score;`  is a variable _declaration_, a statement which sets up a variable by defining a _name_ and identifying the _type_.  
`score = 0;`  is a variable _assignment_ where a value is stored in the named variable, usually the variable must have been declared **before** using it in an assignment, otherwise an error (syntax error) will be reported by the compiler.

### scope and blocks  

A block is a section of code with an explicit start and finish.  

    public void processData() {
      // sample method
    }
Blocks are useful; they create a unit of code which handles a clearly defined action and this may be small or large scale. Blocks can contain variables; _scope_ describes how variables can be used when there are several blocks in the program. Scope is a kind of rule that defines where a variable can be used after it is declared. Local variables and global variables are important examples of scope rules.  

![project classes](https://github.com/compstki/images/blob/master/BlueJ___topic7.png)