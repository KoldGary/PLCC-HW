## Question 2.1
The lexical uses the tokens to define the smallest meaningful units of text.
Syntactic defines how token can be used to a higher form of terminal and structures the tokens 

## Question 2.2
Skip: Tells the parser generator to ignore (not produce tokens for) whatever matches the following pattern.
WS: usually stands for "whitespace" (that’s just a name you gave this rule).
\s+: is a regular expression that matches one or more whitespace characters (spaces, tabs, newlines, etc.).
## Question 2.3

The "<>" Brackets are non terminal symbols to help with variables 

## Question 2.4

If you leave out skip WS, the input "hello world" would cause an error failing the parse command.

## Question 2.5
the plccmk command uncomplies files to help with scanning and parsing the input to what the user type in the file. 
the scan command shows you what is in the file and if the file is grammar corrected to the token coding in the grammar file. 
the parse command makes sure that the file is correct and will either input a error to the file or a OK telling the user that the file is correct. 
