
# Morse conversion from Hackajob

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

The symbols are obtained from [here](https://math.hws.edu/eck/cs225/s03/code.txt).

In the given example … (3 grouped dots) had to be converted to ... (3 separate dots). Never knew there was a character like ….

The map populating [code](https://github.com/MoonBrew/Practice/blob/6f1a0be885e939727b6d8431e0493ff3156c60df/src/Morse.java#L36) was generated using regular expressions in Notepad++
![image](https://user-images.githubusercontent.com/21254995/204086682-1c3a8283-3c10-4950-9f65-9f7e517a539d.png)



## Thoughts
### Realised that the question does not mention of spaces other than those in between...
I Was trying to figure out Example 3 in MorseTest at the same time dealing with trailing and starting spaces in my head.

I was stuck.

The `trim()` came in because my initial code had a single trailing space. With it also came the idea of also dealing with beginning and ending spaces. Now that I have realised that these don't matter. I can consider options without `trim()`, some of which might be more intuitive.

## Unrelated thoughts
### Emacs
I took more than the normal time to create the map populating [code](https://github.com/MoonBrew/Practice/blob/6f1a0be885e939727b6d8431e0493ff3156c60df/src/Morse.java#L36). I assume Emacs/Vim or even Bash would have faster solutions than what I cooked up in Notepad++.

Then when it came to a selecting a Markdown editor, I found out the eclipse one was much better instead of the Emacs options.

Makes you reconsider if learning something like Emacs would be beneficial.

I do like the fact that you can do everything with your keyboard though. And obviously Bash is way more powerful than whatever Notepad++ can do with text files.