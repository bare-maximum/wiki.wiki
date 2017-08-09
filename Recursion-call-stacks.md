[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Background
* A call stack is the order in which functions are to be executed.
* A function which calls a function, adds the inner function to the top of the stack.
* Recursion is a function which calls itself(a function).

## Usage
* Recursive calls rely on the return value of calling itself on a new set of parameters.
* If the call stack did not function the way that it does, this would be impossible.
* If a base case, or some condition which can be met for the purpose of breaking the loop, is not provided in a    recursive function, the function will recurse until the maxmimum call stack is exceeded.
* The maximum call stack is given an arbitrary limit to prevent a computer from becoming stuck in an infinite      loop.