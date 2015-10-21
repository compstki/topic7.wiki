## about parameter passing: by value, by reference  

### Data flow and modular code  
Programs are often organised as groups of sub-programs.
Each sub-program is likely to have local variables and the scope is limited to the sub-program.
Sometimes one sub-program needs to access data stored in a local variable in another sub-program.
Data flow refers to ways in which a programmer can transfer data from one sub-program to another.

A function is able to return a value to the sub-program which called it, this is one way to flow data.

Passing data using parameters is another data-flow technique. It can be used by functions and other sub-programs such as procedures do not return results.

Basic idea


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