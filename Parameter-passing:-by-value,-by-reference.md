## about parameter passing: by value, by reference  

### Data flow and modular code  
Programs are often organised as groups of _sub-programs_.
Each sub-program is likely to have _local_ variables but their scope is limited to the sub-program.
Sometimes one sub-program needs to access data stored in a local variable in _another_ sub-program.
_Data flow_ refers to ways in which a programmer can _transfer data_ from one sub-program to another.

A _function_ is able to return a value to the sub-program which called it, this is one way to flow data between two sub-programs.

Passing data using _parameters_ is another data-flow technique. It can be used by functions and other sub-programs such as procedures which do not return results.  

**Parameters: Basic idea**  
The programmer organises a list of data to be transferred when a sub-program is called. The line of code which calls the sub-program "sends" the data and the called sub-program receives the data.  

**Setting up the parameters for data-flow**  
When a sub-program is _defined_ the programmer adds a list of variables which will store the "incoming" data when the sub-program is called. These variables are known as the _formal parameters_.
When a sub-program is _called_ the programmer adds a list of data items to be "sent". These items are known as the _actual parameters_.  
There must be the _same number_ of actual and formal parameters and each parameter must be a _matching type_. The _order_ in which the parameters appear in the list matters but _names_ used do not.
When the sub-program is called the compiler _matches up_ each actual parameter with a partner formal parameter in the order they appear in the list. This allows data to be flowed between the sub-program blocks.  

> There are two important variations on parameter passing: _pass-by-value_ and _pass-by-reference_.  

### Pass by value  

    public void calculate() {
        int score = 100;
        addExtra(score);
        System.out.println("Score A " + score);
    }

    public void addExtra(int value) {
        int bonus = 50;
        value = value + bonus;
        System.out.println("Final value " + value);
    }

### Pass by reference  

    public void calculateB() {
        int scores[] = {100,200};
        addExtraB(scores);
        for (int i=0;i<scores.length;i++) {
            System.out.println("Final value " + scores[i]);
        }
    }

    public void addExtraB(int[] values) {
        int bonus = 50;
        for (int i=0;i<values.length;i++) {
            values[i] = values[i] + bonus;
        }
    }