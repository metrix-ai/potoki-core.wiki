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
### v2.2.13.1:
```haskell
benchmarked Transform Choice --> 1000000/natural
time                 21.04 ms   (15.60 ms .. 25.37 ms)
                     0.820 R²   (0.666 R² .. 0.909 R²)
mean                 24.05 ms   (21.83 ms .. 26.68 ms)
std dev              5.311 ms   (4.008 ms .. 6.311 ms)
variance introduced by outliers: 78% (severely inflated)

benchmarked Transform Choice --> 1000000/left'(succ)
time                 62.98 ms   (53.46 ms .. 71.23 ms)
                     0.939 R²   (0.867 R² .. 0.983 R²)
mean                 67.03 ms   (62.88 ms .. 74.80 ms)
std dev              10.13 ms   (6.492 ms .. 16.09 ms)
variance introduced by outliers: 56% (severely inflated)

benchmarked Transform Choice --> 1000000/right'(succ)
time                 49.12 ms   (41.34 ms .. 56.37 ms)
                     0.904 R²   (0.790 R² .. 0.982 R²)
mean                 50.05 ms   (44.90 ms .. 54.47 ms)
std dev              9.278 ms   (7.538 ms .. 11.13 ms)
variance introduced by outliers: 70% (severely inflated)

benchmarked Transform Strong --> 1000000/natural
time                 45.22 ms   (37.76 ms .. 56.80 ms)
                     0.895 R²   (0.804 R² .. 0.962 R²)
mean                 46.18 ms   (42.23 ms .. 50.61 ms)
std dev              8.562 ms   (6.757 ms .. 10.41 ms)
variance introduced by outliers: 72% (severely inflated)

benchmarked Transform Strong --> 1000000/first'(succ)
time                 96.03 ms   (79.55 ms .. 120.7 ms)
                     0.922 R²   (0.858 R² .. 0.977 R²)
mean                 74.57 ms   (68.65 ms .. 86.48 ms)
std dev              15.00 ms   (8.520 ms .. 18.82 ms)
variance introduced by outliers: 62% (severely inflated)

benchmarking Transform Strong --> 1000000/second'(succ) ... took 6.961 s, total 56 iterations
benchmarked Transform Strong --> 1000000/second'(succ)
time                 142.1 ms   (129.8 ms .. 156.2 ms)
                     0.978 R²   (0.947 R² .. 0.995 R²)
mean                 118.6 ms   (104.3 ms .. 129.4 ms)
std dev              20.79 ms   (15.81 ms .. 25.27 ms)
variance introduced by outliers: 58% (severely inflated)

benchmarked produceAndConsume/list unit
time                 21.13 ns   (18.98 ns .. 23.80 ns)
                     0.921 R²   (0.887 R² .. 0.957 R²)
mean                 20.04 ns   (19.06 ns .. 21.12 ns)
std dev              3.111 ns   (2.760 ns .. 3.316 ns)
variance introduced by outliers: 79% (severely inflated)

benchmarking produceAndConsume/list list ... took 12.15 s, total 56 iterations
benchmarked produceAndConsume/list list
time                 210.4 ms   (205.7 ms .. 219.1 ms)
                     0.999 R²   (0.997 R² .. 1.000 R²)
mean                 226.1 ms   (219.8 ms .. 243.2 ms)
std dev              17.66 ms   (3.571 ms .. 29.25 ms)
variance introduced by outliers: 19% (moderately inflated)

benchmarked Produce/list by length/100
time                 2.179 μs   (1.953 μs .. 2.397 μs)
                     0.935 R²   (0.900 R² .. 0.965 R²)
mean                 1.622 μs   (1.518 μs .. 1.790 μs)
std dev              440.9 ns   (349.9 ns .. 658.3 ns)
variance introduced by outliers: 92% (severely inflated)

benchmarked Produce/list by length/10000
time                 166.1 μs   (143.2 μs .. 192.5 μs)
                     0.858 R²   (0.795 R² .. 0.904 R²)
mean                 149.1 μs   (139.8 μs .. 159.1 μs)
std dev              33.24 μs   (27.18 μs .. 36.56 μs)
variance introduced by outliers: 90% (severely inflated)

benchmarked Produce/list by length/1000000
time                 18.47 ms   (15.41 ms .. 21.51 ms)
                     0.909 R²   (0.869 R² .. 0.966 R²)
mean                 13.97 ms   (13.16 ms .. 15.27 ms)
std dev              2.396 ms   (1.442 ms .. 3.461 ms)
variance introduced by outliers: 74% (severely inflated)

benchmarked Produce/vector by length/100
time                 52.65 μs   (39.39 μs .. 68.73 μs)
                     0.733 R²   (0.649 R² .. 0.871 R²)
mean                 60.27 μs   (55.25 μs .. 66.39 μs)
std dev              17.86 μs   (14.82 μs .. 19.78 μs)
variance introduced by outliers: 94% (severely inflated)

benchmarking Produce/vector by length/10000 ... took 28.95 s, total 56 iterations
benchmarked Produce/vector by length/10000
time                 540.4 ms   (476.4 ms .. 628.3 ms)
                     0.961 R²   (0.906 R² .. 0.995 R²)
mean                 514.2 ms   (477.5 ms .. 548.5 ms)
std dev              60.45 ms   (44.94 ms .. 80.30 ms)
variance introduced by outliers: 38% (moderately inflated)

benchmarking Produce/vector by length/1000000 ...
```

### branch Active-produce :

```haskell
benchmarked Transform Strong --> 1000000/natural
time                 30.35 ms   (24.87 ms .. 34.77 ms)
                     0.924 R²   (0.835 R² .. 0.993 R²)
mean                 34.20 ms   (31.64 ms .. 39.15 ms)
std dev              7.451 ms   (3.051 ms .. 10.63 ms)
variance introduced by outliers: 75% (severely inflated)

benchmarked Transform Strong --> 1000000/first'(succ)
time                 32.69 ms   (28.83 ms .. 38.44 ms)
                     0.892 R²   (0.786 R² .. 0.985 R²)
mean                 30.27 ms   (28.42 ms .. 33.72 ms)
std dev              5.148 ms   (2.074 ms .. 7.812 ms)
variance introduced by outliers: 69% (severely inflated)

benchmarked Transform Strong --> 1000000/second'(succ)
time                 48.24 ms   (38.93 ms .. 56.08 ms)
                     0.901 R²   (0.732 R² .. 0.995 R²)
mean                 38.44 ms   (34.60 ms .. 42.73 ms)
std dev              9.478 ms   (7.865 ms .. 9.996 ms)
variance introduced by outliers: 79% (severely inflated)

benchmarking Produce/list by length/100 ... took 12.79 s, total 873649 iterations
benchmarked Produce/list by length/100
time                 1.183 μs   (1.066 μs .. 1.274 μs)
                     0.990 R²   (0.976 R² .. 0.997 R²)
mean                 1.184 μs   (1.174 μs .. 1.194 μs)
std dev              18.31 ns   (13.78 ns .. 23.30 ns)

benchmarking Produce/list by length/10000 ... took 6.362 s, total 8231 iterations
benchmarked Produce/list by length/10000
time                 107.6 μs   (84.63 μs .. 136.4 μs)
                     0.936 R²   (0.882 R² .. 1.000 R²)
mean                 118.3 μs   (116.1 μs .. 124.9 μs)
std dev              5.446 μs   (551.0 ns .. 8.535 μs)

benchmarked Produce/list by length/1000000
time                 11.43 ms   (10.57 ms .. 12.16 ms)
                     0.916 R²   (0.758 R² .. 0.998 R²)
mean                 11.88 ms   (11.46 ms .. 13.45 ms)
std dev              1.834 ms   (312.9 μs .. 3.621 ms)
variance introduced by outliers: 67% (severely inflated)

benchmarking Produce/vector by length/100 ... took 11.79 s, total 486353 iterations
benchmarked Produce/vector by length/100
time                 2.041 μs   (1.730 μs .. 2.368 μs)
                     0.964 R²   (0.926 R² .. 0.998 R²)
mean                 2.012 μs   (1.988 μs .. 2.048 μs)
std dev              51.94 ns   (24.91 ns .. 82.30 ns)

benchmarked Produce/vector by length/10000
time                 279.1 μs   (277.3 μs .. 281.9 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 281.6 μs   (281.2 μs .. 282.0 μs)
std dev              689.1 ns   (506.7 ns .. 904.1 ns)

benchmarking Produce/vector by length/1000000 ... took 6.605 s, total 56 iterations
benchmarked Produce/vector by length/1000000
time                 108.8 ms   (105.8 ms .. 111.4 ms)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 108.9 ms   (105.9 ms .. 115.3 ms)
std dev              7.108 ms   (2.092 ms .. 11.87 ms)
variance introduced by outliers: 19% (moderately inflated)

benchmarking Reduce/unit by length/100 ... took 14.93 s, total 3965703 iterations
benchmarked Reduce/unit by length/100
time                 253.0 ns   (244.6 ns .. 259.4 ns)
                     0.998 R²   (0.997 R² .. 1.000 R²)
mean                 252.1 ns   (251.2 ns .. 252.9 ns)
std dev              1.421 ns   (1.181 ns .. 1.723 ns)

benchmarking Reduce/unit by length/10000 ... took 8.647 s, total 36391 iterations
benchmarked Reduce/unit by length/10000
time                 26.45 μs   (26.00 μs .. 26.99 μs)
                     0.999 R²   (0.997 R² .. 1.000 R²)
mean                 26.88 μs   (26.80 μs .. 26.96 μs)
std dev              128.8 ns   (95.72 ns .. 155.7 ns)

benchmarked Reduce/unit by length/1000000
time                 5.207 ms   (5.171 ms .. 5.253 ms)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 5.315 ms   (5.295 ms .. 5.334 ms)
std dev              53.07 μs   (44.07 μs .. 65.13 μs)

benchmarked Reduce/count by length/100
time                 1.740 μs   (1.296 μs .. 2.093 μs)
                     0.789 R²   (0.686 R² .. 0.877 R²)
mean                 1.564 μs   (1.441 μs .. 1.720 μs)
std dev              459.8 ns   (417.2 ns .. 524.8 ns)
variance introduced by outliers: 94% (severely inflated)

benchmarked Reduce/count by length/10000
time                 142.3 μs   (114.3 μs .. 183.1 μs)
                     0.740 R²   (0.643 R² .. 0.839 R²)
mean                 139.1 μs   (128.4 μs .. 153.2 μs)
std dev              38.77 μs   (28.81 μs .. 44.83 μs)
variance introduced by outliers: 95% (severely inflated)

benchmarked Reduce/count by length/1000000
time                 13.58 ms   (11.11 ms .. 16.75 ms)
                     0.755 R²   (0.602 R² .. 0.885 R²)
mean                 15.20 ms   (13.87 ms .. 16.86 ms)
std dev              3.748 ms   (3.282 ms .. 4.248 ms)
variance introduced by outliers: 87% (severely inflated)

benchmarked Reduce/list by length/100
time                 2.774 μs   (2.237 μs .. 3.200 μs)
                     0.886 R²   (0.859 R² .. 0.933 R²)
mean                 2.669 μs   (2.513 μs .. 2.830 μs)
std dev              550.3 ns   (505.0 ns .. 582.0 ns)
variance introduced by outliers: 89% (severely inflated)

benchmarked Reduce/list by length/10000
time                 433.0 μs   (424.9 μs .. 443.1 μs)
                     0.995 R²   (0.991 R² .. 0.998 R²)
mean                 464.6 μs   (457.3 μs .. 472.1 μs)
std dev              24.43 μs   (22.14 μs .. 26.87 μs)
variance introduced by outliers: 32% (moderately inflated)

benchmarking Reduce/list by length/1000000 ... took 11.79 s, total 56 iterations
benchmarked Reduce/list by length/1000000
time                 206.9 ms   (201.7 ms .. 211.8 ms)
                     0.999 R²   (0.997 R² .. 1.000 R²)
mean                 218.5 ms   (213.0 ms .. 239.4 ms)
std dev              15.52 ms   (3.987 ms .. 25.50 ms)
variance introduced by outliers: 19% (moderately inflated)

benchmarked Reduce/fold (Foldl.sum) by length/100
time                 1.615 μs   (1.302 μs .. 2.037 μs)
                     0.765 R²   (0.680 R² .. 0.858 R²)
mean                 1.544 μs   (1.408 μs .. 1.694 μs)
std dev              426.5 ns   (370.3 ns .. 463.4 ns)
variance introduced by outliers: 92% (severely inflated)

benchmarked Reduce/fold (Foldl.sum) by length/10000
time                 111.7 μs   (97.33 μs .. 135.0 μs)
                     0.764 R²   (0.695 R² .. 0.833 R²)
mean                 173.1 μs   (159.2 μs .. 184.0 μs)
std dev              43.51 μs   (39.64 μs .. 46.42 μs)
variance introduced by outliers: 93% (severely inflated)

benchmarked Reduce/fold (Foldl.sum) by length/1000000
time                 12.73 ms   (11.88 ms .. 14.61 ms)
                     0.876 R²   (0.746 R² .. 0.990 R²)
mean                 12.46 ms   (11.97 ms .. 13.97 ms)
std dev              2.141 ms   (1.196 ms .. 4.042 ms)
variance introduced by outliers: 76% (severely inflated)

benchmarked Transduce/take by length/100
time                 2.124 μs   (1.721 μs .. 2.545 μs)
                     0.834 R²   (0.783 R² .. 0.902 R²)
mean                 1.988 μs   (1.843 μs .. 2.151 μs)
std dev              539.8 ns   (412.3 ns .. 759.4 ns)
variance introduced by outliers: 92% (severely inflated)

benchmarked Transduce/take by length/10000
time                 217.0 μs   (177.5 μs .. 261.9 μs)
                     0.849 R²   (0.812 R² .. 0.906 R²)
mean                 194.7 μs   (183.0 μs .. 209.3 μs)
std dev              42.79 μs   (34.32 μs .. 49.25 μs)
variance introduced by outliers: 89% (severely inflated)

benchmarked Transduce/take by length/1000000
time                 16.80 ms   (14.96 ms .. 19.28 ms)
                     0.850 R²   (0.693 R² .. 0.990 R²)
mean                 18.42 ms   (17.38 ms .. 20.13 ms)
std dev              3.444 ms   (2.264 ms .. 4.549 ms)
variance introduced by outliers: 76% (severely inflated)
```