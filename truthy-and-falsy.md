[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Usage
* Truthy values evaluate to true in a boolean evaluation
* Falsy values evaluate to false in a boolean evaluation
* Falsy values include false, "", 0, null, undefined, NaN
* All other values evaluate as true.

## Tips/Gotchas
* A falsy value inside of quotation marks, for example "0", evaluates to true.
* Empty arrays and empty objects evaluate to true.
* when falsy values are compared in a boolean evaluation, they return true, with the exception of null,            undefined, and NaN.
* null and undefined evaluate as equivalent.
* NaN is will not ever evaluate to true, even when compared to NaN.
* Does not work with strict comparison.