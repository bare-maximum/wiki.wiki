[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Basics
* both convert an input string into a string of seemingly random characters of a certain length
* with encryption, once you have the key and encryption method, you can decrypt back to the original value
* once a value is hashed however you cannot reverse that hashed value back to the orignal value


## When would you use both?
* hashing should be used when storing passwords, the hash should be stored in your DB instead of the password, when the user attempts to login you hash the password they enter and compare the hashed value to the value in your db, this way if your db is compromised, no one has user passwords
* encryption should be used when transfering sensitive data over the internet that the end user must be able to see the original value of. 


## Tips/Gotchas
* even though hashes cannot be reversed to their orignal value, hackers can make 'rainbow tables' of common hashes/passwords to cross reference to find your password,