[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Background
* with public private key encryption, every user has a pair of keys, a public and private
* anybody can use the public key
* only the owner should have the private key,
* if data is encrypted using the public key, only the private key can decrypt it,
* if data is encrypted using the private key, only the public key can decrypt it,
* if someone with a public key can decrypt something with it, they then know only the private key was used to encrypt it in the first place

## How is it used?
* an example would be rsa key pairs, when generated you have both an id\_rsa.pub and an id\_rsa file to to able to ssh to another machine without having to give your password everytime, you would copy your id\_rsa.pub file to the machine's known hosts file, when an ssh connection is made, you can decrypt the message with your private id\_rsa file, letting 

