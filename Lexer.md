The lexer (also known as the tokenizer) divides your code into a list of [tokens](https://github.com/iaminfinityiq/programming-language-series/wiki/Tokens). These [tokens](https://github.com/iaminfinityiq/programming-language-series/wiki/Tokens) are important because they will be used to implement syntaxes for your programming language.

The lexer is easy to implement like almost anyone at the intermediate level can do it.
  1. Keep track of the characters in your code. This can be done using a variable called index or just maybe popping off each character from the string (the string was converted into a list of characters)
  2. Make a while loop that is running until your index reaches the end of the string.
  3. Inside your while loop, check if your character is a '+' for example, a '-', or even a digit!
  4. If it is an operator like '+' or '-' or some other symbols like '=', then add the [token](https://github.com/iaminfinityiq/programming-language-series/wiki/Tokens) with the [token type](https://github.com/iaminfinityiq/programming-language-series/wiki/Token-types) of your own character with your name in it.
  5. If it is a whitespace, ignore it (unless you want your line to end with '\n')
  6. If it starts with a digit, then create a number by repetitively adding characters to the number until you hit a non-digit character. In my case, the '.' is also considered as a digit character, but the '.' count must be kept track because if your '.' count is 2 or higher, it is no longer a valid number. Otherwise, add a number [token](https://github.com/iaminfinityiq/programming-language-series/wiki/Tokens) with the value of the specific value to the [tokens](https://github.com/iaminfinityiq/programming-language-series/wiki/Tokens) list.
  7. If you meet an unexpected character, throw an [error](https://github.com/iaminfinityiq/programming-language-series/wiki/Errors) of it.

Here are some test cases to check if you implemented correctly:
  1. 1 + 2 * 3
<br>    Tokens: (`number` `1`) (`plus` `+`) (`number` `2`) (`times` `*`) (`number` `3`)
  2. (24 - 57.35) / (3 + 6 * 8)
<br>    Tokens: (`openparen` `(`) (`number` `24`) (`minus` `-`) (`number` `57.35`) (`closeparen` `)`) (`divide` `/`) (`openparen` `(`) (`number` `3`) (`plus` `+`) (`number` `6`) (`times` `*`) (`numbers` `8`) (`closeparen` `)`)

<br>See where have you been in the course? Check out the [table of contents](https://github.com/iaminfinityiq/programming-language-series/wiki/How-do-you-make-a-language%3F)!