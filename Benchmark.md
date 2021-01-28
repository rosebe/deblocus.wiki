## Encryption

Build and run cipher test:

``` shell
$ cd deblocus/crypto
$ go test -c
$ ./crypto.test -test.bench .
```

A cipher benchmark on AWS t2.micro (1vCPU Xeon E5-2676, 1G Memory):

``` 
$ ./crypto.test -test.bench .
> CPU features:  fpu vme de pse tsc msr pae mce cx8 apic
> CPU features:  sep mtrr pge mca cmov pat pse-36 clflsh mmx fxsr
> CPU features:  sse sse2 sse3 pclmuldq ssse3 cx16 sse4.1 sse4.2 x2apic movbe
> CPU features:  popcnt aes xsave osxsave avx f16c rdrnd hypervisor fsgsbase bmi1
> CPU features:  avx2 smep bmi2 erms invpcid
> CPU AES-hardware=1 NEON-capable=0
Testing block.length=11520
PASS
Benchmark_ChaCha8_xor     300000              5321 ns/op        2164.89 MB/s
Benchmark_ChaCha12_xor    200000              6238 ns/op        1846.60 MB/s
Benchmark_ChaCha20_xor    200000              8017 ns/op        1436.89 MB/s
Benchmark_AES128_ctr      500000              3042 ns/op        3786.89 MB/s
Benchmark_AES192_ctr      500000              3569 ns/op        3227.44 MB/s
Benchmark_AES256_ctr      300000              4084 ns/op        2820.30 MB/s
Benchmark_AES128_ofb      100000             21446 ns/op         537.16 MB/s
Benchmark_AES256_ofb       50000             28968 ns/op         397.68 MB/s
Benchmark_AES128_gcm      300000              5539 ns/op        2079.48 MB/s
Benchmark_AES256_gcm      200000              6606 ns/op        1743.75 MB/s
```

Another on a low end VPS (unknown CPU without AES-NI):

``` 
$ ./crypto.test -test.bench .
> CPU features:  fpu de pse tsc msr pae mce cx8 apic sep
> CPU features:  mtrr pge mca cmov pat pse-36 clflsh mmx fxsr sse
> CPU features:  sse2 sse3 cx16 hypervisor
> CPU AES-hardware=0 NEON-capable=0
Testing block.length=11520
PASS
Benchmark_ChaCha8_xor     200000              8127 ns/op        1417.42 MB/s
Benchmark_ChaCha12_xor    200000             10805 ns/op        1066.15 MB/s
Benchmark_ChaCha20_xor    100000             16052 ns/op         717.65 MB/s
Benchmark_AES128_ctr       10000            144024 ns/op          79.99 MB/s
Benchmark_AES192_ctr       10000            172430 ns/op          66.81 MB/s
Benchmark_AES256_ctr       10000            200511 ns/op          57.45 MB/s
Benchmark_AES128_ofb       10000            143828 ns/op          80.10 MB/s
Benchmark_AES256_ofb       10000            198259 ns/op          58.11 MB/s
Benchmark_AES128_gcm       10000            179469 ns/op          64.19 MB/s
Benchmark_AES256_gcm       10000            235582 ns/op          48.90 MB/s
```

Another on an ARMv8 machine  (aarch64, Cortex-A53, ubuntu 14.04.3):

``` 
$ ./crypto.test -test.bench .
CPU AES-hardware=1 NEON-capable=1
Testing with sample.length=11520
PASS
Benchmark_ChaCha8_xor      30000             49360 ns/op         233.38 MB/s
Benchmark_ChaCha12_xor     20000             69472 ns/op         165.82 MB/s
Benchmark_ChaCha20_xor     10000            110959 ns/op         103.82 MB/s
Benchmark_AES128_ctr       50000             30456 ns/op         378.24 MB/s
Benchmark_AES192_ctr       50000             31095 ns/op         370.47 MB/s
Benchmark_AES256_ctr       50000             35582 ns/op         323.76 MB/s
Benchmark_AES128_ofb       30000             52291 ns/op         220.30 MB/s
Benchmark_AES256_ofb       20000             62666 ns/op         183.83 MB/s
Benchmark_AES128_gcm       30000             44649 ns/op         258.01 MB/s
Benchmark_AES256_gcm       30000             53944 ns/op         213.55 MB/s
```

## Integration

This is a C/S performance test on two AWS c4.large (Intel(R) Xeon(R) CPU E5-2666 v3 @ 2.90GHz) machines.

Scheme:

| VM              | OS                  | service                                  |
| --------------- | ------------------- | ---------------------------------------- |
| ip-172-31-22-81 | ubuntu 14.04 x86_64 | deblocus (server), httperf (HTTP server) |
| ip-172-31-22-80 | ubuntu 14.04 x86_64 | deblocus (client), curl                  |

AES128CTR as the deblocus cipher.

Topology:

``` 
+--------- ip-80 ----------+   <--------   +------------- ip-81 ------------+
| curl --> deblocus-client |   ~ 500Mbps   | deblcus-server --> http-server |
+--------------------------+   -------->   +--------------------------------+
```

> In my tests, the c4.large VM could not obtained more than 500Mbps bandwidth on AWS private network.

Testing:

Download http://localhost:8080/test (it's a HTTP server on ip-172-31-22-81:8080) with curl through socks5 proxy at localhost:9009 (local deblocus client, the peer is deblocus server at ip-172-31-22-81:9008), and collect statistics with sar.

``` 
ubuntu@ip-172-31-22-80:~$ curl --socks5-hostname localhost:9009 \
> localhost:8080/test -o /dev/null
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 5424M    0 5424M    0     0  60.7M      0 --:--:--  0:01:29 --:--:-- 59.1M
```

Result:

![dbc-perf-test@aws-c4.png](https://i.imgur.com/vh5diRf.png)