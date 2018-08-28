# Instance: 
c5.xlarge
# AMI
ami id: ami-0fb5e8a83ab425089


# Version potoki-core:

### * v2.2.8.1:

```haskell
benchmarked Transform Choice --> 1000000/natural
time                 9.543 ms   (9.404 ms .. 9.661 ms)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 9.394 ms   (9.347 ms .. 9.441 ms)
std dev              120.2 μs   (86.36 μs .. 158.2 μs)

benchmarked Transform Choice --> 1000000/left'(succ)
time                 64.40 ms   (53.23 ms .. 77.79 ms)
                     0.933 R²   (0.875 R² .. 0.996 R²)
mean                 54.55 ms   (52.06 ms .. 61.94 ms)
std dev              7.196 ms   (2.694 ms .. 12.35 ms)
variance introduced by outliers: 48% (moderately inflated)

benchmarked Transform Choice --> 1000000/right'(succ)
time                 28.94 ms   (25.69 ms .. 34.62 ms)
                     0.937 R²   (0.884 R² .. 0.993 R²)
mean                 26.98 ms   (25.73 ms .. 28.55 ms)
std dev              3.008 ms   (1.583 ms .. 4.095 ms)
variance introduced by outliers: 45% (moderately inflated)

benchmarked Transform Strong --> 1000000/natural
time                 27.66 ms   (25.62 ms .. 30.17 ms)
                     0.972 R²   (0.932 R² .. 0.998 R²)
mean                 27.82 ms   (26.86 ms .. 29.25 ms)
std dev              2.243 ms   (866.0 μs .. 3.192 ms)
variance introduced by outliers: 27% (moderately inflated)

benchmarked Transform Strong --> 1000000/first'(succ)
time                 58.25 ms   (54.94 ms .. 62.49 ms)
                     0.994 R²   (0.988 R² .. 1.000 R²)
mean                 57.29 ms   (56.40 ms .. 58.60 ms)
std dev              1.793 ms   (983.1 μs .. 2.505 ms)

benchmarking Transform Strong --> 1000000/second'(succ) ... took 6.827 s, total 56 iterations
benchmarked Transform Strong --> 1000000/second'(succ)
time                 110.2 ms   (93.49 ms .. 127.4 ms)
                     0.962 R²   (0.899 R² .. 0.998 R²)
mean                 100.5 ms   (95.22 ms .. 107.8 ms)
std dev              10.37 ms   (6.370 ms .. 13.45 ms)
variance introduced by outliers: 29% (moderately inflated)

benchmarked Produce/Produce monad --> 1000
time                 10.94 ms   (9.648 ms .. 12.43 ms)
                     0.883 R²   (0.807 R² .. 0.948 R²)
mean                 10.02 ms   (9.562 ms .. 10.68 ms)
std dev              1.632 ms   (1.137 ms .. 2.062 ms)
variance introduced by outliers: 74% (severely inflated)

benchmarked Produce/Produce List --> 10000
time                 225.7 μs   (194.4 μs .. 262.8 μs)
                     0.889 R²   (0.852 R² .. 0.936 R²)
mean                 173.8 μs   (163.7 μs .. 185.9 μs)
std dev              35.19 μs   (24.26 μs .. 42.34 μs)
variance introduced by outliers: 87% (severely inflated)

benchmarked Produce/Produce Vector --> 10000
time                 228.9 μs   (191.8 μs .. 268.7 μs)
                     0.875 R²   (0.780 R² .. 0.959 R²)
mean                 258.9 μs   (243.1 μs .. 267.5 μs)
std dev              39.74 μs   (30.78 μs .. 50.96 μs)
variance introduced by outliers: 79% (severely inflated)

benchmarked Produce/produceAlternative --> 10000
time                 735.4 μs   (714.3 μs .. 756.0 μs)
                     0.996 R²   (0.995 R² .. 0.998 R²)
mean                 733.8 μs   (728.0 μs .. 740.2 μs)
std dev              20.35 μs   (16.51 μs .. 28.37 μs)
variance introduced by outliers: 13% (moderately inflated)

benchmarked Consume/Consume List --> 10000
time                 527.7 μs   (502.2 μs .. 548.5 μs)
                     0.993 R²   (0.990 R² .. 0.997 R²)
mean                 508.2 μs   (502.4 μs .. 516.2 μs)
std dev              24.74 μs   (19.22 μs .. 33.57 μs)
variance introduced by outliers: 28% (moderately inflated)

benchmarked Consume/Consume Vector --> 10000
time                 2.174 ms   (2.076 ms .. 2.266 ms)
                     0.986 R²   (0.980 R² .. 0.992 R²)
mean                 2.269 ms   (2.219 ms .. 2.316 ms)
std dev              165.9 μs   (149.9 μs .. 190.7 μs)
variance introduced by outliers: 46% (moderately inflated)

benchmarked Consume/Consume apConcurrently --> 10000
time                 4.778 ms   (4.444 ms .. 5.266 ms)
                     0.975 R²   (0.961 R² .. 0.991 R²)
mean                 5.199 ms   (5.083 ms .. 5.357 ms)
std dev              440.4 μs   (293.7 μs .. 664.2 μs)
variance introduced by outliers: 51% (severely inflated)

benchmarked Consume/Consume Choice right' --> 10000
time                 125.2 ns   (113.5 ns .. 136.2 ns)
                     0.962 R²   (0.940 R² .. 0.986 R²)
mean                 137.2 ns   (133.3 ns .. 139.6 ns)
std dev              9.926 ns   (6.705 ns .. 13.44 ns)
variance introduced by outliers: 45% (moderately inflated)
```

### branch Active-produce :

```haskell
benchmarked Transform Choice --> 1000000/natural
time                 28.38 ms   (22.97 ms .. 33.76 ms)
                     0.849 R²   (0.760 R² .. 0.926 R²)
mean                 20.06 ms   (17.85 ms .. 22.62 ms)
std dev              5.718 ms   (4.276 ms .. 6.608 ms)
variance introduced by outliers: 90% (severely inflated)

benchmarked Transform Choice --> 1000000/left'(succ)
time                 66.07 ms   (55.03 ms .. 77.82 ms)
                     0.907 R²   (0.822 R² .. 0.978 R²)
mean                 56.74 ms   (51.99 ms .. 63.35 ms)
std dev              11.09 ms   (7.189 ms .. 12.63 ms)
variance introduced by outliers: 68% (severely inflated)

benchmarked Transform Choice --> 1000000/right'(succ)
time                 23.42 ms   (18.44 ms .. 30.36 ms)
                     0.760 R²   (0.608 R² .. 0.893 R²)
mean                 22.56 ms   (20.08 ms .. 25.57 ms)
std dev              6.059 ms   (5.366 ms .. 6.551 ms)
variance introduced by outliers: 89% (severely inflated)

benchmarked Transform Strong --> 1000000/natural
time                 35.17 ms   (28.95 ms .. 43.37 ms)
                     0.823 R²   (0.638 R² .. 0.933 R²)
mean                 36.62 ms   (33.08 ms .. 40.33 ms)
std dev              7.967 ms   (5.858 ms .. 10.82 ms)
variance introduced by outliers: 74% (severely inflated)

benchmarked Transform Strong --> 1000000/first'(succ)
time                 37.84 ms   (23.86 ms .. 51.41 ms)
                     0.806 R²   (0.537 R² .. 0.978 R²)
mean                 37.80 ms   (33.26 ms .. 42.32 ms)
std dev              8.800 ms   (7.560 ms .. 9.898 ms)
variance introduced by outliers: 79% (severely inflated)

benchmarked Transform Strong --> 1000000/second'(succ)
time                 36.29 ms   (27.09 ms .. 42.52 ms)
                     0.858 R²   (0.716 R² .. 0.958 R²)
mean                 32.42 ms   (30.12 ms .. 37.30 ms)
std dev              6.180 ms   (4.724 ms .. 8.412 ms)
variance introduced by outliers: 73% (severely inflated)
