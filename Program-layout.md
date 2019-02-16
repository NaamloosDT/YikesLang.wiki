When writing a program in Yikes, you are expected to start the file with metadata tags. Metadata is prefixed with a `^` and end with a `.`.
Metadata may only be set at the beginning of a document. If it's set at the end, throw an error.

Base program layout:
```
$ This is the base metadata for your program. Just info about it. $

^name:exampleprogram.
^author:NaamloosDT.
^description:This is an example program for Yikes.
^version:0\.1.

$ entry indicates the name of the entry method.
  if entry is not set, the program will just start 
  at the beginning of the file. $

^entry:main.

$ variables can be set outside of the entry method and 
  can be accessed from within a method. $

@setvar:newvar-value.

@method:main[
    $ This would print the value given to newvar. $
    @print:var~newvar.
].
```

### File extension
Yikes files use a `.yks` extension. Yikes scripts can have any extension, but `.yks. is preferred for consistency.