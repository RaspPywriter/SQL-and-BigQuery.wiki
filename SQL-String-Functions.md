### SUBSTR
The SUBSTR function will return the requested number of characters from a specified start and end position
#### Syntax
SUBSTR( string, start_position [, length ] )

#### Parameters 
**String:** hard-coded or it can be a column value. 

**Start position:** starting position you want captured, you can count from the front of the string (using positive integers so 1 is at the first position, 2 is the second position, and so on. You can also start counting from the end of the string if you use negative integers, so -1 is the last letter, -2 is the second last letter, and so on.

**Length:** this is an optional argument. You give the number of characters you want returned. If you omit this, you will get back a string that is cut from the start position to the end.

Example: 
SELECT <col1name>, <col2name> from <tablename>
ORDER BY SUBSTR(<col1name>,length(<col1name>)-2)

#### Translate
Returns the string from the first argument after the characters specified in the second argument are translated into the characters specified in the third argument.

Syntax 
TRANSLATE(string, characters, translations)

