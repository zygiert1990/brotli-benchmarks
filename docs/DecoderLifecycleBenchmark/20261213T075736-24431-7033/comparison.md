# DecoderLifecycleBenchmark — jdk-25-0-5

- `main`: 1.24.0-MAIN-0a0ac32db6 (commit 0a0ac32db68a9c2630a53f866c5eab280f1e427b)
- `jni` / `ffm`: 1.24.0-FFM-832268be93 (commit 832268be93f9a6b93ffcfeee067f9dd793dc4428) (`-Dbrotli4j.backend=jni` / `ffm`)
- Java: OpenJDK Runtime Environment Temurin-25.0.5+8 (build 25.0.5+8-LTS); host: Linux 6.8.0-149-generic x86_64, Intel(R) Core(TM) i5-8500 CPU @ 3.00GHz, 16 GB
- Run: `20261213T075736-24431-7033`, mode ALL, extra JMH arguments: `none`

Bars are relative to the worst result of their row. Labels show the value and the change versus `main`; negative is better. ★ marks the best result of a row.

![comparison-performance.svg](comparison-performance.svg)
![comparison-heap.svg](comparison-heap.svg)
![comparison-native.svg](comparison-native.svg)

Native allocation is estimated from async-profiler's `nativemem` samples during the measurement iterations. The profiler doesn't see `ffm`'s own `malloc` downcall: FFM calls libc's `malloc` directly, past the profiler's hook. Its size is exact (the out-parameter cells plus the input buffer per wrapper), so `ffm` values are the measured value plus that count, labelled `measured + FFM malloc`.

## Execution time

`faster` / `slower`: the difference exceeds both JMH error margins (99.9%); otherwise `same`.

| Case | main | jni | ffm | ffm vs jni | ffm vs main |
|---|---|---|---|---|---|
| createAndCloseStream | 0.555 ± 0.008 us/op | 0.516 ± 0.001 us/op | 0.305 ± 0.022 us/op | faster (-40.9%) | faster (-45.0%) |
| createAndCloseStreamOnFourThreads | 0.523 ± 0.006 us/op | 0.516 ± 0.003 us/op | 0.265 ± 0.004 us/op | faster (-48.6%) | faster (-49.3%) |
| createAndDestroyWrapper | 0.503 ± 0.007 us/op | 0.473 ± 0.007 us/op | 0.275 ± 0.009 us/op | faster (-41.9%) | faster (-45.3%) |
| createAndDestroyWrapperOnFourThreads | 0.483 ± 0.003 us/op | 0.464 ± 0.008 us/op | 0.247 ± 0.005 us/op | faster (-46.8%) | faster (-48.9%) |
