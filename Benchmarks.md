# Version potoki-core:

### * v2.2.8.1:

```haskell
benchmarked Transform Choice --> 1000000/natural
time                 14.17 ms   (11.76 ms .. 16.39 ms)
                     0.871 R²   (0.782 R² .. 0.937 R²)
mean                 11.51 ms   (10.62 ms .. 12.41 ms)
std dev              2.272 ms   (1.766 ms .. 2.786 ms)
variance introduced by outliers: 79% (severely inflated)
                                 
benchmarked Transform Choice --> 1000000/left'(succ)
time                 46.94 ms   (35.94 ms .. 59.90 ms)
                     0.894 R²   (0.779 R² .. 0.979 R²)
mean                 59.49 ms   (54.85 ms .. 66.61 ms)
std dev              11.49 ms   (6.917 ms .. 16.96 ms)
variance introduced by outliers: 65% (severely inflated)
                                 
benchmarked Transform Choice --> 1000000/right'(succ)
time                 31.20 ms   (27.90 ms .. 34.31 ms)
                     0.939 R²   (0.833 R² .. 0.989 R²)
mean                 33.75 ms   (32.19 ms .. 36.51 ms)
std dev              4.542 ms   (2.418 ms .. 7.275 ms)
variance introduced by outliers: 52% (severely inflated)
                                 
benchmarked Transform Strong --> 1000000/natural
time                 45.02 ms   (36.64 ms .. 54.73 ms)
                     0.918 R²   (0.832 R² .. 0.985 R²)
mean                 43.17 ms   (40.73 ms .. 45.79 ms)
std dev              5.160 ms   (3.355 ms .. 7.968 ms)
variance introduced by outliers: 44% (moderately inflated)
                                 
benchmarking Transform Strong --> 1000000/first'(succ) ... took 6.667 s, total 56 iterations
benchmarked Transform Strong --> 1000000/first'(succ)
time                 77.02 ms   (53.27 ms .. 103.6 ms)
                     0.877 R²   (0.664 R² .. 0.979 R²)
mean                 104.6 ms   (90.70 ms .. 122.9 ms)
std dev              27.03 ms   (15.70 ms .. 36.17 ms)
variance introduced by outliers: 79% (severely inflated)
                                 
benchmarking Transform Strong --> 1000000/second'(succ) ... took 8.739 s, total 56 iterations
benchmarked Transform Strong --> 1000000/second'(succ)
time                 121.4 ms   (103.0 ms .. 139.9 ms)
                     0.962 R²   (0.923 R² .. 0.994 R²)
mean                 139.2 ms   (130.4 ms .. 151.9 ms)
std dev              16.61 ms   (10.61 ms .. 23.76 ms)
variance introduced by outliers: 38% (moderately inflated)
                                 
benchmarked Produce/Produce monad --> 1000
time                 13.67 ms   (11.29 ms .. 15.65 ms)
                     0.866 R²   (0.787 R² .. 0.927 R²)
mean                 13.51 ms   (12.25 ms .. 14.65 ms)
std dev              2.900 ms   (2.539 ms .. 3.464 ms)
variance introduced by outliers: 84% (severely inflated)
                                 
benchmarked Produce/Produce List --> 10000
time                 219.3 μs   (181.4 μs .. 266.3 μs)
                     0.854 R²   (0.806 R² .. 0.912 R²)
mean                 219.8 μs   (206.6 μs .. 230.6 μs)
std dev              41.18 μs   (35.95 μs .. 49.01 μs)
variance introduced by outliers: 86% (severely inflated)
                                 
benchmarked Produce/Produce Vector --> 10000
time                 228.5 μs   (187.3 μs .. 282.2 μs)
                     0.812 R²   (0.742 R² .. 0.900 R²)
mean                 213.9 μs   (197.4 μs .. 241.8 μs)
std dev              64.52 μs   (44.05 μs .. 112.3 μs)
variance introduced by outliers: 94% (severely inflated)
                                 
benchmarked Produce/produceAlternative --> 10000
time                 1.034 ms   (899.4 μs .. 1.164 ms)
                     0.924 R²   (0.892 R² .. 0.959 R²)
mean                 1.129 ms   (1.083 ms .. 1.197 ms)
std dev              191.1 μs   (138.5 μs .. 275.8 μs)
variance introduced by outliers: 83% (severely inflated)
                                 
benchmarked Consume/Consume List --> 10000
time                 702.2 μs   (617.7 μs .. 797.8 μs)
                     0.909 R²   (0.875 R² .. 0.944 R²)
mean                 716.6 μs   (676.6 μs .. 780.4 μs)
std dev              153.7 μs   (115.8 μs .. 224.3 μs)
variance introduced by outliers: 90% (severely inflated)
                                 
benchmarked Consume/Consume Vector --> 10000
time                 2.777 ms   (2.413 ms .. 3.050 ms)
                     0.938 R²   (0.916 R² .. 0.960 R²)
mean                 2.869 ms   (2.768 ms .. 3.056 ms)
std dev              422.1 μs   (312.4 μs .. 663.2 μs)
variance introduced by outliers: 77% (severely inflated)
                                 
benchmarked Consume/Consume apConcurrently --> 10000
time                 5.657 ms   (3.999 ms .. 7.478 ms)
                     0.703 R²   (0.567 R² .. 0.851 R²)
mean                 6.514 ms   (5.995 ms .. 6.997 ms)
std dev              1.594 ms   (1.353 ms .. 1.879 ms)
variance introduced by outliers: 91% (severely inflated)
                                 
benchmarked Consume/Consume Choice right' --> 10000
time                 146.1 ns   (127.5 ns .. 163.1 ns)
                     0.928 R²   (0.900 R² .. 0.962 R²)
mean                 141.1 ns   (134.6 ns .. 152.7 ns)
std dev              29.23 ns   (17.37 ns .. 52.63 ns)
variance introduced by outliers: 87% (severely inflated)
```

### branch Active-produce :

```haskell
benchmarked Transform Choice --> 1000000/natural
time                 22.90 ms   (18.45 ms .. 27.51 ms)
                     0.868 R²   (0.761 R² .. 0.954 R²)
mean                 18.21 ms   (16.74 ms .. 20.27 ms)
std dev              4.277 ms   (3.393 ms .. 6.320 ms)
variance introduced by outliers: 85% (severely inflated)
                           
benchmarked Transform Choice --> 1000000/left'(succ)
time                 59.29 ms   (47.13 ms .. 77.76 ms)
                     0.877 R²   (0.755 R² .. 0.981 R²)
mean                 67.80 ms   (62.02 ms .. 75.63 ms)
std dev              12.87 ms   (10.13 ms .. 17.63 ms)
variance introduced by outliers: 65% (severely inflated)
                           
benchmarked Transform Choice --> 1000000/right'(succ)
time                 21.02 ms   (17.03 ms .. 24.90 ms)
                     0.882 R²   (0.793 R² .. 0.954 R²)
mean                 19.58 ms   (18.31 ms .. 21.20 ms)
std dev              3.353 ms   (2.894 ms .. 4.329 ms)
variance introduced by outliers: 70% (severely inflated)
                           
benchmarked Transform Strong --> 1000000/natural
time                 55.73 ms   (30.77 ms .. 78.43 ms)
                     0.672 R²   (0.485 R² .. 0.872 R²)
mean                 47.14 ms   (40.66 ms .. 56.71 ms)
std dev              15.72 ms   (11.52 ms .. 21.62 ms)
variance introduced by outliers: 92% (severely inflated)
                           
benchmarked Transform Strong --> 1000000/first'(succ)
time                 28.94 ms   (9.346 ms .. 43.83 ms)
                     0.561 R²   (0.095 R² .. 0.887 R²)
mean                 48.28 ms   (40.16 ms .. 70.82 ms)
std dev              33.54 ms   (17.80 ms .. 50.18 ms)
variance introduced by outliers: 94% (severely inflated)
                           
benchmarked Transform Strong --> 1000000/second'(succ)
time                 55.88 ms   (37.95 ms .. 77.33 ms)
                     0.800 R²   (0.514 R² .. 0.949 R²)
mean                 48.30 ms   (40.46 ms .. 58.06 ms)
std dev              16.70 ms   (13.50 ms .. 21.74 ms)
variance introduced by outliers: 91% (severely inflated)
