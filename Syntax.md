Yikes has a weird syntax. That's easy to see. I don't expect anyone to write proper programs using this language, but it _should_ be as easy as some other languages.

## Syntax specification
Yikes is written to ignore all line breaks and spaces. It's up to the developer what indentation style they prefer.

Every call in Yikes is started with an `@` to start a call, and a `.` to end a call. 
This also applies to loops, if/else statements etc. parameters are passed with a `:`. 
If no `:` is present, a call does not have any parameters. Parameters are divided with `-`.

Example:
```
@methodname:parameter1-parameter2-parameter3.
```
Example without parameters:
```
@methodname.
```

### If-statements
If-statements are called as if these are methods. If-statements can an infinite number of boolean parameters. Instead of ending an if-statement with a `.`, you indicate the start of the contents of it with a `[` and end it with a `]`.

Example:
```
@if:parameter1-parameter2[
    @methodname:parameter1-parameter2.
    @methodname2:parameter1-parameter2.
].
```

You can also implement else-statements. Else-statements are implemented in a similar way, but do not take any parameters.

Example:
```
@if:parameter1-parameter2[
    @methodname:parameter1-parameter2.
    @methodname2:parameter1-parameter2.
].
@else[
    @methodname:parameter1-parameter2.
    @methodname2:parameter1-parameter2.
].
```

Elseif is achieved by having another If-statement inside of the contents of the Else statement.

Example:
```
@if:parameter1-parameter2[
    @methodname:parameter1-parameter2.
    @methodname2:parameter1-parameter2.
].
@else[
    @if:parameter1-parameter2[
        @methodname:parameter1-parameter2.
        @methodname2:parameter1-parameter2.
    ].
].
```

### Variables
Variables are also implemented in a similar way to method calls.

Example:
```
@setvar:varname-value.
```
Where `varname` is the name for your new variable and `value` is its new value.

## Passing variables as parameters
Passing variables as parameters is done by prefixing the variable name with `var~`.

Example:
```
@methodname:var~varname.
```

As such, variables can also be passed to set names for new variables. This means variable names can easily get set dynamically.

### Methods
Methods in Yikes are set similar to contents of if/else statements:

Example:
```
@method:methodname[
    @methodname:parameter1-parameter2.
].
```

### Comments
Comments in Yikes start with a $ and end with a $.

Example:
```
@method:methodname[
    $ This is my super cool method $
    $        Do you like it?       $
    @methodname:parameter1-parameter2.
].
```