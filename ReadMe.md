# File encoder and decoder in C

This was my first project that took a mode and filename from command-line arguments. It reads a file one character at a time and applies a three-character shift.

```sh
gcc -Wall -Wextra -o cypher cypher.c
./cypher -e sample.txt
./cypher -d sample.txt
```

The program writes `dest.txt`, deletes the input file, then renames the temporary file to the original filename. Try it on a copy of a text file: a failed write, delete or rename can leave you without the original. The shift logic also has limited character handling and is not suitable for arbitrary binary data.

This is a text transformation exercise, not encryption for private files. There is no key, and anyone can reverse the shift.
