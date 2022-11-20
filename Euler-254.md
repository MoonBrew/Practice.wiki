### Source
* https://www.hackerrank.com/contests/projecteuler/challenges/euler254/problem?isFullScreen=true
* https://projecteuler.net/problem=254

### Progress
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

### Thoughts
I wasn't really convinced about test-first type of development until recently. The argument that convinced me was that for any good program you will always come back to it and there is a high chance you will want to modify it or fix a bug. Both of thesse mean that the code has to be readable the first time it is written. My current way of coding in no way resulted in readable code and I experienced the drawbacks of this first hand when I can back to this code.