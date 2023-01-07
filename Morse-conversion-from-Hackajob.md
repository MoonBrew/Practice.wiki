### The problem
> Today's challenge is about English.
>
> We want you to write a program that converts Morse code to English text and English text to Morse code. You can choose your favourite programming language to solve the challenge. 
As a rule, for every Morse sentence, we should consider a space between Morse letters, and three spaces between morse words (" " => "   ") (also two spaces in English are equivalent to six spaces in Morse ).
>
> If the Morse code that is going to be translated is not valid or the spacing is not correct, you should ouput 'Invalid Morse Code Or Spacing'.
>
> INPUT
>
> boolean    morseToEnglish  
^^ true if the given input text is in morse and false if it is in English
>
> string    textToTranslate  
^^ a string containing the text we wish to translate
>
> OUTPUT
>
> string translatedText  
^^ a string containing the input text, translated
>
> EXAMPLE
>
> Input  
false,"The wizard quickly jinxed the gnomes before they vaporized."
>
> Output  
> \- …. . .-- .. --.. .- .-. -.. --.- ..- .. -.-. -.- .-.. -.-- .--- .. -. -..- . -.. - …. . --. -. --- -- . … -… . ..-. --- .-. . - …. . -.-- …- .- .--. --- .-. .. --.. . -.. .-.-.-
>
> CONSTRAINTS
>
> 0 < nrCharacters <= 100 000

### Answer
The answer is [here](https://github.com/MoonBrew/Practice/tree/master/src/Morse).

The symbols are obtained from [here](https://math.hws.edu/eck/cs225/s03/code.txt).
In the given example "…" (3 grouped dots) had to be converted to "..." (3 separate dots). Never knew there was a character like "…".
The map populating [code](https://github.com/MoonBrew/Practice/blob/6f1a0be885e939727b6d8431e0493ff3156c60df/src/Morse.java#L36) was generated using regular expressions in Notepad++
![image](https://user-images.githubusercontent.com/21254995/204086682-1c3a8283-3c10-4950-9f65-9f7e517a539d.png)

### Thoughts
##### Realised that the question does not mention of spaces other than those in between...
I was trying to figure out solving in-between spaces at the same time dealing with trailing and starting spaces in my head.
I was stuck.
This was not needed though. I was adding trim() without thinking if I needing it.
The `trim()` came in because my initial code had a single trailing space. With it also came the idea of also dealing with beginning and ending spaces. Now that I have realised that these don't matter, I can consider options without `trim()`, some of which might be more intuitive.

##### I spent way more time...
... than 1 hour 30 minutes which was alloted. I need to learn to be faster.
I couldn't use the editor they wanted me to use. I had to use my own eclipse.

##### The simplest approach...
... is not what comes to mind immediately through. I wanted to deal with spaces separately. But the simples approach needed the trim at end for removing the extra end space that got added.
It felt less intuitive.
And even more intuitive would be to use the map to handle spaces, for a space with 3 spaces. But then a space shouldn't be added after converting a space

##### So `split()`...
It became pretty clear quickly that `split()` won't make the job simple for converting multiple spaces in Morse to English. This is due to the special conditions of handling space.
Yet it did make the English to Morse conversion really simple.

Thinking further, two different `split()` could easily solve this, one for space and another one for the letters. But that would mean two passes. Maybe in a language like Python this feels more straightforward as it hides the details. In Java, where you are aware of more details, it feels better to be able to do it in a single pass.

##### When using a single pass...
... and converting from Morse to English, as I encounter a " " (single space ) or "\ \ \ " (triple space), that is considered an end of a letter/word. Easy to use that as the delimiter. But for "      " (six spaces), this should be converted into "  " (two spaces). Each "   " (three spaces) should be a converted to a " " (single space). The delimiter is not the same for spaces conversion. Sometimes its a non-space and sometimes it is a space. Another example is ".   ." (three spaces delimited by non-space).

##### I am stuck again...
... with the spaces for Morse to English conversion. Multiple scenarios were circling in my mind leading me on an a endless thought cycle. Again what helped me was writing down the examples:
- 1 space - is a delimiter for letters -> no space but convert collected symbols to a letter
- 2 space - should give error
- 3 space - should be a single space between words
- 5 space - should give error
- 6 space - should be a double space between words.
How to organize these?
Clearly all other cases also mean the first case. But I shouldn't be follow the first scenario for every space I encounter.
The delimiter for a space group is a non-space (can't be end of string because of below).
Also was thinking of spaces at beginning and end. But the question doesn't mention those so I skipped those. The above examples are for inbetween letters and words.

##### Empty string inputs...
Apparently, I did not consider empty string as input (it did say no. of chars can be 0). For English to Morse, it should return an empty string but from Morse to English, it should say invalid morse/spacing.
Also what about " "(single) and "  "(double) spaces as Morse input? If its 3 spaces or its multiples, I convert to English else I give an invalid morse/spacing error.
Also, the first letter need not be capitalized.

### Final thoughts
The final solution is much simpler. The incremental approach and being close to examples helped skip unneeded complex thought lines. The solution seems just enough and required just enough work.
The tests give a sense of confidence. Prevents need to double check. Could the sense of confidence be false? Yes they could! This happened when I used the `trim()`. The previous code added 3 spaces without me even noticing: 1 after the previous letter, then a space for space with 1 more after this (space) letter

### Unrelated thoughts
##### Emacs
I took more than the normal time to create the map populating [code](https://github.com/MoonBrew/Practice/blob/6f1a0be885e939727b6d8431e0493ff3156c60df/src/Morse.java#L36). I assume Emacs/Vim or even Bash would have faster solutions than what I cooked up in NotePad++.
Then when it came to a selecting a MarkDown editor, I found out the eclipse one was much better instead of the Emacs options.
Makes you reconsider if learning something like Emacs would be beneficial.
I do like the fact that you can do everything with your keyboard though. And obviously Bash is way more powerful than whatever Notepad++ can do with text files.
