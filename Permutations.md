> The number n!, read "n factorial", is precisely the number of ways we can rearrange n things into a new order.

> In a similar manner, the number of **arrangements** of k items from n objects is sometimes called a [partial permutation](https://en.wikipedia.org/wiki/Partial_permutation "Partial permutation") or a [k-permutation](https://en.wikipedia.org/wiki/Permutation#k-permutations_of_n). It can be written as n P k (which reads "n permute k"), and is equal to the number n ( n − 1 ) ⋯ ( n − k + 1 ) (also written as n ! / ( n − k ) ! ).

- Had to change from array to Set to remove order comparison issues.  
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
