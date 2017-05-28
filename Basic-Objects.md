### Vector
* vector is a group of primitive values of the same type. 
* It can be a group of numbers, true/false values, texts, and values of some other type. 
* It is one of the building blocks of all R objects.

#### Numeric vectors
 1.5
numeric(5) - create a zero vector of given length
c(1,2,3,4) - combine several vectors & make one
> c(1,2,3,4)
[1] 1 2 3 4
> x
 [1] 0 0 0 0 0 0 0 0 0 0
> c(x,5)
 [1] 0 0 0 0 0 0 0 0 0 0 5
> d = c(1,2)
> m = c(5,6)
>
> z = c(d,m)
> z
[1] 1 2 5 6
> z = c(d,m,c(8,8,8))
> z
[1] 1 2 5 6 8 8 8

seq() - Produces a numeric sequence
 seq(1,10,2)
[1] 1 3 5 7 9
 seq(3, length.out =10)
[1]  3  4  5  6  7  8  9 10 11 12

#### Logical Vectors
TRUE
FALSE
* z > 4
[1] FALSE FALSE  TRUE  TRUE  TRUE  TRUE  TRUE

> c(1,2) > c(2,1)
[1] FALSE  TRUE
> c(2,3) > c(1,2,-1,3)
[1]  TRUE  TRUE  TRUE FALSE
>
> c(2>1,3>2,2>-1,3>3)
[1]  TRUE  TRUE  TRUE FALSE

> 1 %in% c(1,2,3)
[1] TRUE
>
> 10 %in% c(1,2,3)
[1] FALSE
>
> c(1,4) %in% c(1,2,3,4,5)
[1] TRUE TRUE
>
> c(1,8) %in% c(1,2,3,4,5)
[1]  TRUE FALSE

#### Character Vector
> "hello world"
[1] "hello world"
>
>
> c("hello","world")
[1] "hello" "world"
>
>
>
> d = c("hello","world")
> e = c("hello","world")
>
> d == e
[1] TRUE TRUE
>
>
>
>
> c("hello","world") = "hello, world"
Error in c("hello", "world") = "hello, world" :
  target of assignment expands to non-language object
> c("hello","world") == "hello, world"
[1] FALSE FALSE
>
>
> 'Hi "Hello" how are you'
[1] "Hi \"Hello\" how are you"
> cat('Hi "Hello" how are you')
Hi "Hello" how are you>

#### Subsetting Vectors
> v1 <- c(1,2,3,4)
> v1[2]
[1] 2
> v1[1]
[1] 1
> v1[0]
numeric(0)
> v1[2:4]
[1] 2 3 4
> v1[-1]
[1] 2 3 4
>
>
>
> v1[-1]
[1] 2 3 4
> v1[-3]
[1] 1 2 4
>
> v1[v1 <= 2]
numeric(0)
> v1
[1] 11  5 55 55 77 77
>
>
>
>
>
> v1[v1 <= 22]
[1] 11  5
> v1 <= 22
[1]  TRUE  TRUE FALSE FALSE FALSE FALSE
> mask = v1 <= 22
>
>
> v1[mask]
[1] 11  5
>
> v1[v1 ^ 2 - v1 + 1 >= 0]
[1] 11  5 55 55 77 77
>
>
>
> v1^ 2
[1]  121   25 3025 3025 5929 5929
>
>
>
> v1 ^ 2 - v1 + 1
[1]  111   21 2971 2971 5853 5853
>
>
> v1 ^ 2
[1]  121   25 3025 3025 5929 5929

#### Named Vectors


