[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Usage
* Generators are a new type of function.
* Functions cannot be paused. Generators can be paused.
* Generator syntax is similar to function syntax, except that an asterisk * is placed immediately in front of the   name, like so `function *coolFunc(){...}`.
* Generators use a new keywork yield, which returns a value and pauses the generator.
* The Generator must be manually restarted.
* To aid in resuming, generators have iterators, which denote whether or not all yields in the generator have       been hit.
* A value must be passed to the yield to resume the generator.