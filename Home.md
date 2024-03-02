Welcome to the 42_get_next_line wiki!

# Link Collection

## Buffer
https://github.com/Madasanya/hidden/blob/main/buffer.pdf

## Static Variable:
https://en.wikipedia.org/wiki/Static_variable

## About free-ing statics:
https://stackoverflow.com/questions/10716013/can-i-free-static-and-automatic-variables-in-c

## Why not making the buffer size 1 byte large:

read and write both use (int file descriptor, memory buffer, size_t bytes) and they return ssize_t bytes read. You DO NOT WANT a 1 byte buffer for read except in very special cases. Modern disks have large fetch buffers, modern filesystems read and write really big chunks. All because it is a more efficient use of resources.

Example: Compellent SAN storage uses a preferred internal block size of 2 MB. The ufs filesystem has a default buffer size of 1MB.

So if you periodically read 1 byte at a time, after a while the rest of the data that came in with your original read request is flushed from the cache and has to be read again.

Look at it this way, you are asking the system to pitch 99.99999% of every read when you request 1 byte, then twiddle your vitrual thumbs for a while. Then come back for byte #2.

Aus <https://www.unix.com/programming/177585-maximum-buffer-size-read.html> 

## Gcc documentation (search for -D)
https://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html

## Result for Preprocessor-Controlling:
https://gcc.gnu.org/onlinedocs/gcc/Preprocessor-Options.html#Preprocessor-Options

## File desriptor things:
https://www.systutorials.com/how-to-get-a-file-pointer-from-a-file-descriptor-and-how-to-get-a-file-descriptor-from-a-file-pointer-in-c-on-linux/

## Array Decay
https://riptutorial.com/c/example/13402/misunderstanding-array-decay
https://stackoverflow.com/questions/18662581/unable-to-pass-an-address-of-array-of-type-char-2-to-function-taking-char

## read
https://man7.org/linux/man-pages/man2/read.2.html

## getline
https://man7.org/linux/man-pages/man3/getline.3.html

## Retrieve filename from file descriptor in C:
https://stackoverflow.com/questions/1188757/retrieve-filename-from-file-descriptor-in-c

## Tester:
github.com/Tripouille/gnlTester