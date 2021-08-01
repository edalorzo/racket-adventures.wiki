Again, I'm just solving algorithms to learn a bit of Racket in the process. This time I worked on the [Palindrome Number Problem](https://leetcode.com/problems/palindrome-number/).

The problem explicitly says you cannot use strings, possibly because they want to force you to use arithmetic to reverse the numbers, something I already did in the [Reverse Integer Problem](https://github.com/edalorzo/racket-adventures/wiki/Reversing-Integers). However, I decided to first try to solve the problem with strings to learn a bit about Racket's string procedures.

### Reversing a String

```scheme
(define/contract (is-palindrome x)
  (-> exact-integer? boolean?)
  (let* ([s (number->string x)]
         [r (list->string (reverse (string->list s)))])
    (string=? s r)))
```

### String Random Access

Then I thought that one solution to the problem could consist of having two iterators, one going from the left and another from the right (i.e. in reverse order) and as they go, I could compare the head character to the tail character, and at the moment one is different the string is not a palindrome. If string random access is O(1), the solution should be O(n) in the worst case.

```scheme
(define/contract (is-palindrome x)
  (-> exact-integer? boolean?)
  (let* ([str (number->string x)]
         [size (string-length str)])
    (for/and ([x (in-inclusive-range 0 (- size 1))]
              [y (in-inclusive-range (- size 1) 0 -1)]) 
        (eqv? (string-ref str x) (string-ref str y)))))
```

### Streams

Then I thought this could be a cool opportunity to explore Racket's streams functions since I could have a similar algorithm just iterating over numbers. I could decompose the number in its digits from the left and from the right and do the same comparison. I know I failed to make the first element lazy, but LeetCode is running Racket 1.7, and they don't have support for `stream-lazy`, and I was too lazy to find an alternative solution.

```scheme
(define (size-of n)
  (if (zero? n) n (inexact->exact (floor (/ (log (abs n)) (log 10))))))

(define int->stream 
    (case-lambda
        [(x) (int->stream x (size-of x))]
        [(x p) (if (zero? x) empty-stream
                (let-values ([(q r) (quotient/remainder x (expt 10 p))])
                    (stream-cons q (int->stream r (- p 1) ))))]))

(define (reversed-int->stream x)
    (if (zero? x) empty-stream 
        (let-values ([(x r) (quotient/remainder x 10)])
            (stream-cons r (reversed-int->stream x)))))

(define/contract (is-palindrome x)
  (-> exact-integer? boolean?)
  (if (>= x 0)
    (let ([n (quotient (+ (size-of x) 1) 2)])
        (if (> n 0) 
            (for/and ([a (int->stream x)] 
                      [b (reversed-int->stream x)]) 
                (eqv? a b))
            #t))
    #f))
```

### Suggested Solution

Finally, I played a bit with the suggested solution which I imagined was going to be reversing the integer and comparing it to the original one. I just reused my code for the [Reverse Integer Problem](https://github.com/edalorzo/racket-adventures/wiki/Reversing-Integers) problem.

```scheme
(define (reverse-int x [rev 0])
  (if (zero? x) rev
    (let-values ([(q r) (quotient/remainder x 10)])
        (reverse-int q (+ (* rev 10) r)))))

(define/contract (is-palindrome x)
  (-> exact-integer? boolean?)
  (if (not (or (< x 0) (and (zero? (remainder x 10)) (not (= x 0)))))
    (let ([r (reverse-int x)])
        (eqv? x r))
    #f))
```