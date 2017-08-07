[<< back to table of contents](https://github.com/bare-maximum/wiki/wiki)

## What is it?
* SHA-1 (short for Secure Hash Algorithm) is one of several cryptographic hash functions.

* SHA-1 is most often used to verify that a file has been unaltered. This is done by producing a checksum before the file has been transmitted, and then again once it reaches its destination.

## How it relates to Git
* Now that we know what a hash is, we find us wondering, what exactly is the input data that Git uses to get to the commit hash? Let’s start with a very abstract idea and iterate on it until we have a strong understanding of Git’s internal commit representation. In principle it looks like this in pseudo code.

- sha1(
    meta data
        commit message
        commiter
        commit date
        author
        authoring date
    Hash-Of-Entire-Working-Directory (bear, with me!)
- )
* It’s a SHA-1 hash over a bunch of meta data (commit message etc) and the hash of the entire snapshot of the working directory with all it’s files and folders. Let that sink in for a second. It’s a hash over some meta data and another hash.