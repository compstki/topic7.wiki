## about parameter passing: by value, by reference  

### Data flow, modular code and parameters  
Program code is often organised as a _group of sub-programs_, this is called _modular programming_.
Each sub-program is likely to have _local_ variables with scope limited to the sub-program.
Sometimes one sub-program needs to access data stored in a local variable in _another_ sub-program.  

**Data flow**  
_Data flow_ refers to ways in which a programmer can organise _data transfer_ from one sub-program to another. (Not every sub-program requires data-flow or parameter passing).  

> A _function_ is able to return a value to the sub-program which called it, this is one technique to flow data between two sub-programs.  

Passing data using _parameters_ is another data-flow technique. A parameter is a data item sent to a sub-program and used by the sub-program as part of its operation. Parameters may be used by functions and other sub-programs such as procedures which do not return results.  

**Parameters: Basic idea**  
The programmer organises a list of data items to be transferred when one sub-program calls another. The line of code which calls another sub-program "sends" the data items. The called sub-program "receives" the data items.  

**Setting up the parameters for data-flow**  
* When a sub-program is _defined_ the programmer adds a list of variables which will store the "incoming" data when the sub-program is called. These variables are known as the _formal parameters_.  
* In the code which _calls_ sub-program the programmer adds a list of data items to be "sent". These items are known as the _actual parameters_. Actual parameters can be values, variables or an expression which evaluates to a value.  

The _number_ of actual and formal parameters must be the same , each parameter pair must be a _matching type_ and the _order_ in which the parameters appear must match. The _names_ used do not need to match.
When the sub-program is called the compiler _matches up_ each actual parameter with a partner formal parameter in the order they appear in the list. This allows data to be flowed between the sub-program blocks.  

> There are two important variations on parameter passing: _pass-by-value_ and _pass-by-reference_.  

### Pass by value  

    public void calculate() {
        int score = 100;
        addExtra(score);                    // score is the actual parameter
        System.out.println("Score is " + score);
    }

    public void addExtra(int dataItem) {    // dataItem is the formal parameter
        int bonus = 50;
        dataItem = dataItem + bonus;        // dataItem is used as a local variable
        System.out.println("Final value " + dataItem);
    }

As the title says the value of the actual parameter is passed to the formal parameter. A _copy_ of the value 100 is passed to `addExtra` and stored in the local variable `dataItem`. dataItem is updated inside the addExtra method to become 150 which is then displayed. When the calculate method resumes and execute the line to print the score variable, the value displayed will be 100. score has not been updated, rather a copy of its value was updated in another local variable in another method.

The data flow here is called data-flow: IN since the 100 was passed in to the addExtra method. Data-flow: IN is used when no change to the original is required. 

Analogy:
On cloud-based services such as Google Apps and Office 365 users can share documents with others. Usually a user will send a link to their document. If the shared link is view only then others users must make a copy of the document before editing. Any changes affect only the copy and not the original. This is similar to how pass by value operates.  

### Pass by reference  

    public void calculateB() {
        int scores[] = {100,200};
        addExtraB(scores);
        for (int i=0;i<scores.length;i++) {
            System.out.println("Final value " + scores[i]);
        }
    }

    public void addExtraB(int[] dataList) {
        int bonus = 50;
        for (int i=0;i<dataList.length;i++) {
            dataList[i] = dataList[i] + bonus;
        }
    }  

Pass by reference is a more complex concept.  

**Example**    

When the calculateB method calls the addExtraB method the score array (actual parameter) is passed and corresponds with the dataList variable (formal parameter).
However dataList does not now contain {100, 200}, it contains a reference to scores. Within the rest of the addExtraB method every time dataList is used this will be substituted by scores.
The consequence is that when an array element in dataList is updated then in fact the change takes place in scores. When the calculateB method goes to display the final value this will include the changes made by the addExtraB method.

**Analogy:**  
Following the example above for sharing a document on a cloud-based service suppose the first user sent a link which had editing permission. When another user uses the link to open the document it is the very same original document owned by the first user. When a sharing user edits this document the original version is changed. The link has passed a reference which means changes refer back to the original rather than a copy. This is similar to how pass by reference works.  

### Data-flow and pass by reference  

When parameters passed by reference affect the original variables then the data-flow is said to be OUT since new or updated data comes OUT of the called sub-program and goes back to the calling module. Only variables can be actual parameters when using pass by reference.  

### Java and parameter passing  

In some languages a programmer can choose whether to use pass by value or pass by reference. Java passes basic data types like int, float and char as pass by value only. Structured types like arrays and objects behave as passed by reference, (there is a technical difference).  