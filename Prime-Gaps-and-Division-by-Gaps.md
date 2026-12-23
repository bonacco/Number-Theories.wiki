* Gaps between primes increase gradually as prime numbers get bigger. As new records are set, the gaps between these records alternate and seem random.

* When you divide a prime number by the gap it is followed by until the next prime, you always get rational numbers with decimals.

* The decimals can be predicted by the integer part of the division result and the gap the division used. Claude identified the following scenarios

> * * 1. 1. 1. 1. Gap 4, by last digit: endings 0, 1, 5, 6 always give .75, and endings 2, 3, 7, 8 always give .25.
> * * 1. 1. 1. 1. Gap 6, by last digit: endings 0 and 5 give .1666…, and endings 3 and 8 give .8333…
> * * 1. 1. 1. 1. Gap 4, by digit sum: a digit sum ≡ 0 (mod 3) gives .25, and ≡ 1 gives .75. By the same sieving argument as gap 6, a digit sum ≡ 2 can't occur at all, so I'd expect no gap-4 results there.
> * * 1. 1. 1. 1. Gap 8, by digit sum: a digit sum ≡ 0 (mod 3) gives .625, and ≡ 1 gives .375. This explains your exception 1109/8 = 138.625, since 1+3+8 = 12. It isn't random.
> * * 1. 1. 1. 1. Last two digits: nothing new. Every forced class was already forced by the last digit.
> * * 1. 1. 1. 1. Other conditions: mod 7, 11 and 13 also force decimals for gaps 4 and 6, but they're invisible in the digits. Larger gaps need combined conditions (mod 15), and only gaps 14, 16 and 22 show any.

* One particular example is noticeable in this pattern. When the gap is 6, the endings 3 and 8 within the integer part of the result always result in .8333... in the decimal part of the result.


