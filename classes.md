[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)


## Usage
* ES6 brings a new instantiation pattern to the table, namely ES6 classes.
* Defines and instantiates classes.
* Creating subclasses.
* Super calls from subclasses.
* Creates a linked object upon instantiation, meaning changes to the prototype will affect already existing         objects.
* Base classes do not use the keyword 'extends'.
* Methods created using method shorthand.
* If a constructor function is not created one will be created for you.
* Possible to make a class expression. Same syntax as a function expression but for classes.
* Can refer to classname from within the class definition body.
* A subclass cannot have an empty constructor, it must at least have a call to super. Alternatively it can omit a   constructor altogether.
* You can refer to superclass methods by using super.methodname().
* You must call super in a derived class before you can use the keyword this.
