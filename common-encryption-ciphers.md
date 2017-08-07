[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## Basics
* a cipher is an algorithm for performing encryption
* can be either symmetric - algorithms that use only one key for both encryption and decryption and asymmetric - which use different keys for encryption and decryption


## List
* Triple DES - (data encryption standard) - uses three keys, 56 bits long, slowly being phased out, symmetric
* RSA - asymmetric, we commonly use it to let us ssh without passwords, 
* blowfish - symmetric, splits message to be encrypted to blocks of 64 bits long, decripting them individually, free, and flexible, bcrypt uses blowfish as it's algorithm
* twofish - symmetric, successor to blowfish, uses 256 bit keys, uses only one key, very fast, freely available, truecrypt uses this algorithm
* AES - (advanced encryption standard) - symmetric, 128, 192, or 256 bit keys, considered impervious to attacks, except brute force
