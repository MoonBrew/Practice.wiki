### Problem from
* https://www.hackerrank.com/contests/projecteuler/challenges/euler254/problem?isFullScreen=true
* https://projecteuler.net/problem=254

So far a brute force attempt stops being feasible at i = 47.

* Added optimizations such as a map for repeated combinations.
* BigInteger for arbitrary precision because both int and long would stop working below i = 200.
* Figured a way to get the lowest number whose digits will add to sum i.
    * different that the brute force where I was counting all numbers and checking
    * Have to figure out how to move on from here.
         * Can try to find all the combinations of digits for a sum
         * But this space is really large.
* Have to deal with duplicates blowing up the call stack.
    * Saves the map though.