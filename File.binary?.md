### File.binary?(file)

Returns whether or not +file+ is a binary non-image file, i.e. executable, shared object, ect.

Note that this is **NOT** guaranteed to be 100% accurate. It performs a "best guess" based on a simple test of the first `File.blksize` characters, or 4096, whichever is smaller.

By default it will check to see if more than 30 percent of the characters are non-text characters. If so, the method returns true. You can configure this percentage by passing your own as a second argument.

```
Example:

  File.binary?('somefile.exe') # => true
  File.binary?('somefile.txt') # => false
```
