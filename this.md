[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Background
* 'this' is a keyword referencing call time scope.
* in the global context 'this' is the window object.

## Usage
* 'this' can be bound to a particular context using the call, apply, or bind methods.
* If call, apply, or bind are not used, the 'this' binding is defined by the execution context at call time.

## Tips/Gotchas
* 'this' is bound to whatever is to the left of the decimal at call time. foo.bar(), 'this' would reference foo.
* if there is no decimal, 'this' references the window, unless call, apply, or bind have been used.