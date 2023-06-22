## Table of Contents

- [Notice](#notice)
- [AdaptiveAvgPool2d](#adaptiveavgpool2d)
- [InstanceNorm](#instancenorm)
- [LeakyReLU](#leakyrelu)
- [Linear](#linear)
- [MaxPool2d](#maxpool2d)
- [ReLU](#relu)
- [Softmax](#softmax)

## Notice

All benchmarks run on [NVIDIA V100](https://www.nvidia.com/en-us/data-center/v100).

## AdaptiveAvgPool2d

![plot](https://github.com/kakaobrain/trident/assets/7459074/9d6a8bb3-c9b7-4b71-bdb8-0f0f7d9a24aa)

```text
adaptive avg pool2d forward:
   output_size     torch   trident
0          2.0  2.674750  0.056673
1          4.0  0.681592  0.027180
2          8.0  0.254319  0.020148
3         16.0  0.108910  0.017214
4         32.0  0.032676  0.011313
5         64.0  0.018398  0.008895
6        128.0  0.017477  0.008222
7        256.0  0.029015  0.008140
```

## InstanceNorm

![plot](https://github.com/kakaobrain/trident/assets/7459074/7af95850-cf46-4eba-ab26-63d063a19016)

```text
instance norm forward:
   num_elements     torch   trident
0          32.0  0.071406  0.011823
1          64.0  0.055868  0.009814
2         128.0  0.048466  0.010518
3         256.0  0.051484  0.011913
4         512.0  0.057495  0.016487
5        1024.0  0.070489  0.027044
6        2048.0  0.108941  0.047392
7        4096.0  0.181300  0.088568
8        8192.0  0.325089  0.171972
9       16384.0  0.621822  0.337800
```

## LeakyReLU

![plot](https://github.com/kakaobrain/trident/assets/7459074/13996ed4-253e-41c4-95c9-3bbfb969e203)

```text
leaky relu forward:
   num_cols     torch   trident
0     512.0  0.005504  0.005263
1    1024.0  0.005520  0.005446
2    2048.0  0.005784  0.005978
3    4096.0  0.006682  0.006957
4    8192.0  0.008136  0.008328
5   16384.0  0.010255  0.011294
6   32768.0  0.014950  0.016309
7   65536.0  0.025260  0.027570
8  131072.0  0.045089  0.048405
9  262144.0  0.086880  0.089369
```

## Linear

![plot](https://github.com/kakaobrain/trident/assets/7459074/f82deb98-0baa-4c7c-ac1b-2e28609d06be)

```text
linear forward:
   num_elements     torch   trident
0          32.0  0.009273  0.006282
1          64.0  0.009788  0.007533
2         128.0  0.012333  0.008691
3         256.0  0.016456  0.011658
4         512.0  0.013279  0.017511
5        1024.0  0.040999  0.028747
6        2048.0  0.014599  0.054214
7        4096.0  0.017139  0.102840
8        8192.0  0.020701  0.197125
9       16384.0  0.026777  0.395783
```

## MaxPool2d

![plot](https://github.com/kakaobrain/trident/assets/7459074/7fe901c9-8229-4676-ade0-70d0b6ab502e)

```text
max pooling 2d forward:
   kernel_size     torch   trident
0          2.0  0.021877  0.020992
1          4.0  0.018514  0.018560
2          8.0  0.020355  0.020183
3         16.0  0.043146  0.021415
4         32.0  0.198227  0.028965
5         64.0  0.771331  0.032390
6        128.0  2.531445  0.031227
7        256.0  9.251635  0.067939
```

## PReLU

![plot](https://github.com/kakaobrain/trident/assets/7459074/9c36dcbc-361d-46ef-9715-b619f728eea6)

```text
prelu forward:
   num_cols     torch   trident
0     512.0  0.006316  0.005192
1    1024.0  0.006017  0.005466
2    2048.0  0.006274  0.006223
3    4096.0  0.006941  0.007633
4    8192.0  0.008435  0.009363
5   16384.0  0.011436  0.012760
6   32768.0  0.016443  0.017107
7   65536.0  0.026957  0.030860
8  131072.0  0.047647  0.058471
9  262144.0  0.089080  0.105310
```

## ReLU

![plot](https://github.com/kakaobrain/trident/assets/7459074/4b3ecc45-c967-4c3b-a6e0-c8eb037a76f9)

```text
relu forward:
   num_cols     torch   trident
0     512.0  0.005309  0.005412
1    1024.0  0.005770  0.005330
2    2048.0  0.005722  0.005946
3    4096.0  0.006767  0.006518
4    8192.0  0.008180  0.008042
5   16384.0  0.010305  0.011368
6   32768.0  0.015052  0.016794
7   65536.0  0.025640  0.027385
8  131072.0  0.045274  0.049169
9  262144.0  0.087305  0.090258
```

## Softmax

![plot](https://github.com/kakaobrain/trident/assets/7459074/004b6e11-c3a7-4c56-af61-dfd34008a3fe)

```text
softmax forward:
   num_elements     torch   trident
0          32.0  0.005725  0.005563
1          64.0  0.005751  0.005811
2         128.0  0.006403  0.005674
3         256.0  0.006141  0.005940
4         512.0  0.007113  0.006051
5        1024.0  0.008995  0.006589
6        2048.0  0.008644  0.007028
7        4096.0  0.010151  0.007623
8        8192.0  0.012883  0.009675
9       16384.0  0.018371  0.014348
```


