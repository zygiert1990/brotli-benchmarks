# DecoderOneShotBenchmark — jdk-25-0-5

- `main`: 1.24.0-MAIN-0a0ac32db6 (commit 0a0ac32db68a9c2630a53f866c5eab280f1e427b)
- `jni` / `ffm`: 1.24.0-FFM-832268be93 (commit 832268be93f9a6b93ffcfeee067f9dd793dc4428) (`-Dbrotli4j.backend=jni` / `ffm`)
- Java: OpenJDK Runtime Environment Temurin-25.0.5+8 (build 25.0.5+8-LTS); host: Linux 6.8.0-149-generic x86_64, Intel(R) Core(TM) i5-8500 CPU @ 3.00GHz, 16 GB
- Run: `20261213T100602-37167-23303`, mode ALL, extra JMH arguments: `none`

Bars are relative to the worst result of their row. Labels show the value and the change versus `main`; negative is better. ★ marks the best result of a row.

![comparison-performance.svg](comparison-performance.svg)
![comparison-heap.svg](comparison-heap.svg)
![comparison-native.svg](comparison-native.svg)

Native allocation is estimated from async-profiler's `nativemem` samples during the measurement iterations. The profiler doesn't see `ffm`'s own `malloc` downcall: FFM calls libc's `malloc` directly, past the profiler's hook. Its size is exact (the out-parameter cells plus the input buffer per wrapper), so `ffm` values are the measured value plus that count, labelled `measured + FFM malloc`.

## Execution time

`faster` / `slower`: the difference exceeds both JMH error margins (99.9%); otherwise `same`.

| Case | main | jni | ffm | ffm vs jni | ffm vs main |
|---|---|---|---|---|---|
| decompress · data=text, inputSize=256 bytes | 3.015 ± 0.013 us/op | 3.001 ± 0.021 us/op | 2.631 ± 0.086 us/op | faster (-12.3%) | faster (-12.7%) |
| decompress · data=text, inputSize=16384 bytes | 21.7 ± 0.060 us/op | 22.2 ± 0.055 us/op | 21.4 ± 0.090 us/op | faster (-3.3%) | faster (-1.1%) |
| decompress · data=text, inputSize=131072 bytes | 191 ± 0.976 us/op | 189 ± 1.279 us/op | 187 ± 0.380 us/op | faster (-0.9%) | faster (-2.0%) |
| decompress · data=random, inputSize=256 bytes | 1.016 ± 0.011 us/op | 1.010 ± 0.022 us/op | 0.592 ± 0.009 us/op | faster (-41.4%) | faster (-41.7%) |
| decompress · data=random, inputSize=16384 bytes | 3.220 ± 0.065 us/op | 3.138 ± 0.046 us/op | 2.605 ± 0.074 us/op | faster (-17.0%) | faster (-19.1%) |
| decompress · data=random, inputSize=131072 bytes | 19.4 ± 0.350 us/op | 20.0 ± 0.402 us/op | 19.2 ± 0.325 us/op | faster (-4.1%) | same (-1.0%) |
