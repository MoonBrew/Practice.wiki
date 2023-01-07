> The number n!, read "n factorial", is precisely the number of ways we can rearrange n things into a new order.

> In a similar manner, the number of **arrangements** of k items from n objects is sometimes called a [partial permutation](https://en.wikipedia.org/wiki/Partial_permutation "Partial permutation") or a [k-permutation](https://en.wikipedia.org/wiki/Permutation#k-permutations_of_n). It can be written as n P k (which reads "n permute k"), and is equal to the number n ( n − 1 ) ⋯ ( n − k + 1 ) (also written as n ! / ( n − k ) ! ).

## Find All Permutations

- Had to change from array to `Set` to remove order comparison issues.  
- Adding a array to a collection :
	- The addAll needs a Collection subclass.  
	- So need to add the array to a list.  
		- `Arrays.asList()`  
	- Apparently `Collections.addAll` is faster
- So Array needs a type in Java so can't just use `[]` or `{}` alone  
- Need `new Type [] {elements}`
- Tried fulfiling 1 test at a time without thinking ahead.  
	- Breaks down the problem further.  
	- Revealed that adding empty string to a set might be a problem.  
	- Found that `"" + word.charAt(1) + word.charAt(0)` gives String but `word.charAt(1) + word.charAt(0) + ""` gives number.
	- Now need a loop only at 3-letter words.
- Got an infinite recursion when not forming the subword properly. The subword was same as the original word from the start and probably each time.
- Repetitions of letters
	- Due to a Set being used the duplicates will be removed.
		- Is there a faster way?
			- Remove the duplicate letter first?
- How to use inline latex?

## Find Next Permutation

- The default way of doing this is
	1. Find all permutations using above
	2. Sort
	3. Find next. Return -1 if last one.
- There is some kind of use of the above algorithm for a shortcut.
	- First letter is following some sequence
		- Is the sequence based on original sequence? Only for the first call.
		- The idea of 'next' implies ordering and we can assume its lexical ascending. Order matters here. ^note1
			- Sorting in ascending will help here.
	- Rest are all the permutations.
	- Might be possible to jump in the middle of above algorithm and get next.
	- Based on [[Permutations code#^note1]], the last element will always be in descending order.
	- What about repetition?
		- The algorithm repeats previous entries.
		- Hard to see final next element.
			- The solution is to compare if the next element produced is greater.
				- if not find the next of this one
				- if yes, this is the correct next element
	- Is this really faster?
		- Need at least 1 calls to permutations albeit with a smaller word.
		- It seems like it is worse than the previous method
	- How to cast a `char []` to a `Character []`? Or add a `char []` to a list?
		- Had to do individually
			- Adding a `char` to a `List<Character>` seems to have no problem.  
		Again had problems converting a `List<Character>` to `char []`
	- How to reverse a list?
	- Made a mistake of comparing two Character objects. Had to use `equals()`
	- Should I replace first occurrence of a letter in the case the letter is repeated and still get subword permutations?
	- Somehow the repetitions are being handled
		- I suspect that the calls to permutations is eliminating duplicates in the subWord.
		- Maybe some edge case is still not covered.

>  `Arrays.asList(T… a)` returns a fixed-size list backed by the specified array. (Changes to the returned list "write through" to the array.) This method acts as bridge between array-based and collection-based APIs, in combination with `Collection.toArray`. The returned list is serializable and implements `RandomAccess`.

> This method also provides a convenient way to create a fixed-size list initialized to contain several elements:  
> 	`List<String> stooges = Arrays.asList("Larry", "Moe", "Curly");`
