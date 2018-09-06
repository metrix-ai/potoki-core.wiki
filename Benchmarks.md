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
benchmarked Produce/list by length/100
time                 25.64 ns   (24.71 ns .. 26.39 ns)
                     0.981 R²   (0.959 R² .. 0.992 R²)
mean                 22.35 ns   (21.21 ns .. 23.43 ns)
std dev              3.622 ns   (2.968 ns .. 5.272 ns)
variance introduced by outliers: 81% (severely inflated)

benchmarked Produce/list by length/10000
time                 17.90 ns   (16.52 ns .. 19.80 ns)
                     0.935 R²   (0.911 R² .. 0.963 R²)
mean                 22.83 ns   (22.02 ns .. 23.52 ns)
std dev              2.719 ns   (2.188 ns .. 3.072 ns)
variance introduced by outliers: 72% (severely inflated)

benchmarked Produce/list by length/1000000
time                 22.39 ns   (20.13 ns .. 24.59 ns)
                     0.938 R²   (0.906 R² .. 0.967 R²)
mean                 20.85 ns   (19.96 ns .. 22.24 ns)
std dev              3.923 ns   (2.939 ns .. 6.256 ns)
variance introduced by outliers: 85% (severely inflated)

benchmarked Produce/vector by length/100
time                 28.90 ns   (25.88 ns .. 32.21 ns)
                     0.913 R²   (0.878 R² .. 0.949 R²)
mean                 28.11 ns   (26.65 ns .. 29.80 ns)
std dev              5.162 ns   (4.441 ns .. 5.949 ns)
variance introduced by outliers: 85% (severely inflated)

benchmarked Produce/vector by length/10000
time                 32.39 ns   (27.64 ns .. 35.90 ns)
                     0.918 R²   (0.846 R² .. 0.977 R²)
mean                 30.61 ns   (29.09 ns .. 32.10 ns)
std dev              4.833 ns   (4.247 ns .. 5.178 ns)
variance introduced by outliers: 78% (severely inflated)

benchmarked Produce/vector by length/1000000
time                 31.76 ns   (27.53 ns .. 35.34 ns)
                     0.918 R²   (0.875 R² .. 0.964 R²)
mean                 28.51 ns   (27.16 ns .. 30.00 ns)
std dev              4.841 ns   (4.496 ns .. 5.164 ns)
variance introduced by outliers: 81% (severely inflated)

benchmarked Consume/unit by length/100
time                 18.99 ns   (15.53 ns .. 21.63 ns)
                     0.911 R²   (0.885 R² .. 0.956 R²)
mean                 21.34 ns   (20.15 ns .. 24.27 ns)
std dev              5.464 ns   (3.031 ns .. 11.59 ns)
variance introduced by outliers: 92% (severely inflated)

benchmarked Consume/unit by length/10000
time                 18.95 ns   (16.84 ns .. 20.80 ns)
                     0.923 R²   (0.886 R² .. 0.961 R²)
mean                 22.87 ns   (21.94 ns .. 24.19 ns)
std dev              3.595 ns   (2.459 ns .. 6.159 ns)
variance introduced by outliers: 79% (severely inflated)

benchmarked Consume/unit by length/1000000
time                 23.07 ns   (20.31 ns .. 25.59 ns)
                     0.943 R²   (0.907 R² .. 0.984 R²)
mean                 21.59 ns   (20.68 ns .. 23.32 ns)
std dev              4.296 ns   (3.060 ns .. 6.912 ns)
variance introduced by outliers: 86% (severely inflated)

benchmarked Consume/count by length/100
time                 1.892 μs   (1.495 μs .. 2.262 μs)
                     0.843 R²   (0.806 R² .. 0.914 R²)
mean                 1.921 μs   (1.794 μs .. 2.036 μs)
std dev              421.0 ns   (377.4 ns .. 460.1 ns)
variance introduced by outliers: 90% (severely inflated)

benchmarked Consume/count by length/10000
time                 135.6 μs   (122.6 μs .. 154.4 μs)
                     0.824 R²   (0.740 R² .. 0.892 R²)
mean                 189.5 μs   (176.5 μs .. 203.1 μs)
std dev              43.78 μs   (40.93 μs .. 50.61 μs)
variance introduced by outliers: 89% (severely inflated)

benchmarked Consume/count by length/1000000
time                 19.15 ms   (15.46 ms .. 23.17 ms)
                     0.825 R²   (0.667 R² .. 0.938 R²)
mean                 19.68 ms   (17.80 ms .. 21.26 ms)
std dev              4.010 ms   (3.606 ms .. 4.435 ms)
variance introduced by outliers: 80% (severely inflated)

benchmarked Consume/list by length/100
time                 2.523 μs   (2.215 μs .. 2.925 μs)
                     0.846 R²   (0.787 R² .. 0.901 R²)
mean                 3.231 μs   (3.007 μs .. 3.395 μs)
std dev              664.4 ns   (619.2 ns .. 697.0 ns)
variance introduced by outliers: 88% (severely inflated)

benchmarked Consume/list by length/10000
time                 505.9 μs   (487.6 μs .. 523.0 μs)
                     0.991 R²   (0.986 R² .. 0.994 R²)
mean                 496.4 μs   (488.2 μs .. 504.6 μs)
std dev              28.73 μs   (24.02 μs .. 32.57 μs)
variance introduced by outliers: 35% (moderately inflated)

benchmarking Consume/list by length/1000000 ... took 11.44 s, total 56 iterations
benchmarked Consume/list by length/1000000
time                 201.5 ms   (196.6 ms .. 206.5 ms)
                     0.999 R²   (0.999 R² .. 1.000 R²)
mean                 212.7 ms   (206.4 ms .. 236.5 ms)
std dev              17.57 ms   (2.269 ms .. 28.67 ms)
variance introduced by outliers: 28% (moderately inflated)

benchmarked Consume/fold (Foldl.sum) by length/100
time                 2.383 μs   (2.129 μs .. 2.973 μs)
                     0.842 R²   (0.786 R² .. 0.896 R²)
mean                 2.293 μs   (2.148 μs .. 2.436 μs)
std dev              481.8 ns   (390.3 ns .. 529.7 ns)
variance introduced by outliers: 89% (severely inflated)

benchmarked Consume/fold (Foldl.sum) by length/10000
time                 254.9 μs   (214.3 μs .. 280.4 μs)
                     0.901 R²   (0.841 R² .. 0.943 R²)
mean                 253.9 μs   (238.8 μs .. 265.0 μs)
std dev              48.98 μs   (43.95 μs .. 52.26 μs)
variance introduced by outliers: 89% (severely inflated)

benchmarked Consume/fold (Foldl.sum) by length/1000000
time                 26.28 ms   (22.61 ms .. 30.45 ms)
                     0.901 R²   (0.828 R² .. 0.969 R²)
mean                 22.49 ms   (20.90 ms .. 24.41 ms)
std dev              4.207 ms   (3.506 ms .. 5.085 ms)
variance introduced by outliers: 74% (severely inflated)

benchmarked Transform/take by length/100
time                 123.4 ns   (102.2 ns .. 144.0 ns)
                     0.905 R²   (0.879 R² .. 0.957 R²)
mean                 104.2 ns   (99.06 ns .. 113.3 ns)
std dev              21.86 ns   (14.03 ns .. 32.81 ns)
variance introduced by outliers: 87% (severely inflated)

benchmarked Transform/take by length/10000
time                 91.33 ns   (85.97 ns .. 101.1 ns)
                     0.891 R²   (0.829 R² .. 0.942 R²)
mean                 120.4 ns   (113.2 ns .. 128.6 ns)
std dev              27.39 ns   (24.43 ns .. 34.11 ns)
variance introduced by outliers: 91% (severely inflated)

benchmarked Transform/take by length/1000000
time                 92.54 ns   (83.07 ns .. 103.4 ns)
                     0.862 R²   (0.797 R² .. 0.927 R²)
mean                 113.5 ns   (106.6 ns .. 120.3 ns)
std dev              23.65 ns   (21.15 ns .. 25.26 ns)
variance introduced by outliers: 87% (severely inflated)
```

### branch Active-produce :

```haskell
benchmarking Produce/list by length/100 ... took 14.32 s, total 3965703 iterations
benchmarked Produce/list by length/100
time                 253.2 ns   (240.8 ns .. 261.9 ns)
                     0.996 R²   (0.988 R² .. 1.000 R²)
mean                 252.9 ns   (251.7 ns .. 254.7 ns)
std dev              2.541 ns   (1.491 ns .. 3.400 ns)

benchmarking Produce/list by length/10000 ... took 8.139 s, total 36391 iterations
benchmarked Produce/list by length/10000
time                 26.95 μs   (26.57 μs .. 27.68 μs)
                     0.999 R²   (0.996 R² .. 1.000 R²)
mean                 26.98 μs   (26.93 μs .. 27.10 μs)
std dev              126.1 ns   (35.32 ns .. 190.0 ns)

benchmarked Produce/list by length/1000000
time                 4.844 ms   (4.819 ms .. 4.858 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 4.926 ms   (4.909 ms .. 4.944 ms)
std dev              47.23 μs   (39.74 μs .. 58.09 μs)

benchmarking Produce/vector by length/100 ... took 11.91 s, total 591227 iterations
benchmarked Produce/vector by length/100
time                 1.766 μs   (1.655 μs .. 1.845 μs)
                     0.994 R²   (0.982 R² .. 1.000 R²)
mean                 1.704 μs   (1.689 μs .. 1.715 μs)
std dev              22.63 ns   (14.54 ns .. 26.23 ns)

benchmarked Produce/vector by length/10000
time                 231.0 μs   (185.1 μs .. 257.1 μs)
                     0.939 R²   (0.767 R² .. 0.992 R²)
mean                 227.8 μs   (224.1 μs .. 235.6 μs)
std dev              8.808 μs   (5.094 μs .. 13.42 μs)

benchmarking Produce/vector by length/1000000 ... took 6.290 s, total 56 iterations
benchmarked Produce/vector by length/1000000
time                 104.2 ms   (101.7 ms .. 106.9 ms)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 102.5 ms   (99.77 ms .. 107.2 ms)
std dev              6.016 ms   (1.855 ms .. 10.33 ms)
variance introduced by outliers: 18% (moderately inflated)

benchmarking Reduce/unit by length/100 ... took 14.29 s, total 3965703 iterations
benchmarked Reduce/unit by length/100
time                 255.8 ns   (250.7 ns .. 258.7 ns)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 251.9 ns   (251.1 ns .. 252.5 ns)
std dev              1.079 ns   (930.7 ps .. 1.310 ns)

benchmarking Reduce/unit by length/10000 ... took 8.160 s, total 36391 iterations
benchmarked Reduce/unit by length/10000
time                 26.85 μs   (26.68 μs .. 27.04 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 26.94 μs   (26.92 μs .. 26.97 μs)
std dev              44.28 ns   (25.39 ns .. 64.02 ns)

benchmarked Reduce/unit by length/1000000
time                 4.867 ms   (4.838 ms .. 4.907 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 4.947 ms   (4.933 ms .. 4.961 ms)
std dev              36.85 μs   (27.98 μs .. 50.78 μs)

benchmarked Reduce/count by length/100
time                 1.404 μs   (1.147 μs .. 1.759 μs)
                     0.816 R²   (0.773 R² .. 0.915 R²)
mean                 1.452 μs   (1.345 μs .. 1.579 μs)
std dev              391.5 ns   (322.2 ns .. 439.4 ns)
variance introduced by outliers: 93% (severely inflated)

benchmarked Reduce/count by length/10000
time                 154.9 μs   (123.1 μs .. 189.2 μs)
                     0.767 R²   (0.691 R² .. 0.847 R²)
mean                 141.5 μs   (131.9 μs .. 156.8 μs)
std dev              38.07 μs   (31.35 μs .. 43.82 μs)
variance introduced by outliers: 92% (severely inflated)

benchmarked Reduce/count by length/1000000
time                 16.71 ms   (12.35 ms .. 20.29 ms)
                     0.769 R²   (0.581 R² .. 0.875 R²)
mean                 15.95 ms   (14.43 ms .. 17.79 ms)
std dev              4.176 ms   (3.836 ms .. 4.523 ms)
variance introduced by outliers: 86% (severely inflated)

benchmarked Reduce/list by length/100
time                 1.937 μs   (1.781 μs .. 2.114 μs)
                     0.882 R²   (0.814 R² .. 0.942 R²)
mean                 2.901 μs   (2.698 μs .. 3.068 μs)
std dev              606.3 ns   (542.8 ns .. 760.4 ns)
variance introduced by outliers: 88% (severely inflated)

benchmarked Reduce/list by length/10000
time                 447.1 μs   (433.2 μs .. 462.9 μs)
                     0.993 R²   (0.989 R² .. 0.996 R²)
mean                 457.0 μs   (450.8 μs .. 463.5 μs)
std dev              22.27 μs   (19.98 μs .. 25.34 μs)
variance introduced by outliers: 29% (moderately inflated)

benchmarking Reduce/list by length/1000000 ... took 11.22 s, total 56 iterations
benchmarked Reduce/list by length/1000000
time                 197.1 ms   (194.1 ms .. 200.6 ms)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 207.8 ms   (202.7 ms .. 220.4 ms)
std dev              14.03 ms   (3.664 ms .. 23.08 ms)
variance introduced by outliers: 19% (moderately inflated)

benchmarked Reduce/fold (Foldl.sum) by length/100
time                 1.248 μs   (1.065 μs .. 1.521 μs)
                     0.784 R²   (0.701 R² .. 0.877 R²)
mean                 1.472 μs   (1.361 μs .. 1.601 μs)
std dev              392.6 ns   (320.8 ns .. 442.1 ns)
variance introduced by outliers: 92% (severely inflated)

benchmarked Reduce/fold (Foldl.sum) by length/10000
time                 133.1 μs   (104.4 μs .. 169.7 μs)
                     0.721 R²   (0.626 R² .. 0.817 R²)
mean                 168.4 μs   (153.8 μs .. 180.8 μs)
std dev              42.12 μs   (38.60 μs .. 45.09 μs)
variance introduced by outliers: 92% (severely inflated)

benchmarked Reduce/fold (Foldl.sum) by length/1000000
time                 17.80 ms   (13.73 ms .. 22.81 ms)
                     0.825 R²   (0.633 R² .. 0.971 R²)
mean                 17.52 ms   (15.69 ms .. 19.32 ms)
std dev              4.150 ms   (3.345 ms .. 4.611 ms)
variance introduced by outliers: 85% (severely inflated)

benchmarked Transduce/take by length/100
time                 1.761 μs   (1.389 μs .. 2.105 μs)
                     0.815 R²   (0.739 R² .. 0.883 R²)
mean                 1.671 μs   (1.541 μs .. 1.817 μs)
std dev              422.0 ns   (386.7 ns .. 450.8 ns)
variance introduced by outliers: 92% (severely inflated)

benchmarked Transduce/take by length/10000
time                 132.3 μs   (112.9 μs .. 169.3 μs)
                     0.745 R²   (0.680 R² .. 0.835 R²)
mean                 185.9 μs   (173.0 μs .. 198.4 μs)
std dev              46.11 μs   (39.32 μs .. 61.31 μs)
variance introduced by outliers: 92% (severely inflated)

benchmarked Transduce/take by length/1000000
time                 16.49 ms   (12.69 ms .. 21.26 ms)
                     0.809 R²   (0.680 R² .. 0.935 R²)
mean                 17.37 ms   (15.66 ms .. 18.78 ms)
std dev              3.925 ms   (3.549 ms .. 4.362 ms)
variance introduced by outliers: 81% (severely inflated)
```