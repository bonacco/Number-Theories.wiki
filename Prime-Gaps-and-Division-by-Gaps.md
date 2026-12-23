* Gaps between primes increase gradually as prime numbers get bigger. As new records are set, the gaps between these records alternate and seem random.

* When you divide a prime number by the gap it is followed by until the next prime, you always get rational numbers with decimals.

* The decimals can be predicted by the integer part of the division result and the gap the division used. Claude identified the following scenarios

> Gap 4, by last digit: endings 0, 1, 5, 6 always give .75, and endings 2, 3, 7, 8 always give .25.
> Gap 6, by last digit: endings 0 and 5 give .1666…, and endings 3 and 8 give .8333…
> Gap 4, by digit sum: a digit sum ≡ 0 (mod 3) gives .25, and ≡ 1 gives .75. By the same sieving argument as gap 6, a digit sum ≡ 2 can't occur at all, so I'd expect no gap-4 results there.
> Gap 8, by digit sum: a digit sum ≡ 0 (mod 3) gives .625, and ≡ 1 gives .375. This explains your exception 1109/8 = 138.625, since 1+3+8 = 12. It isn't random.
> Last two digits: nothing new. Every forced class was already forced by the last digit.
> Other conditions: mod 7, 11 and 13 also force decimals for gaps 4 and 6, but they're invisible in the digits. Larger gaps need combined conditions (mod 15), and only gaps 14, 16 and 22 show any.

* One particular example is noticeable in this pattern. When the gap is 6, the endings 3 and 8 within the integer part of the result always result in .8333... in the decimal part of the result.

<google-sheets-html-origin style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">
2 | Gaps | Prime/Gap | PrevPrime/Gap
-- | -- | -- | --
3 | 1 | 3 | 2
5 | 2 | 2.5 | 1.5
7 | 2 | 3.5 | 2.5
11 | 4 | 2.75 | 1.75
13 | 2 | 6.5 | 5.5
17 | 4 | 4.25 | 3.25
19 | 2 | 9.5 | 8.5
23 | 4 | 5.75 | 4.75
29 | 6 | 4.833333333 | 3.833333333
31 | 2 | 15.5 | 14.5
37 | 6 | 6.166666667 | 5.166666667
41 | 4 | 10.25 | 9.25
43 | 2 | 21.5 | 20.5
47 | 4 | 11.75 | 10.75
53 | 6 | 8.833333333 | 7.833333333
59 | 6 | 9.833333333 | 8.833333333
61 | 2 | 30.5 | 29.5

</google-sheets-html-origin>

