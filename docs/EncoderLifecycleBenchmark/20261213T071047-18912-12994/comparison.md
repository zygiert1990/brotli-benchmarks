# EncoderLifecycleBenchmark — jdk-25-0-5

- `main`: 1.24.0-MAIN-0a0ac32db6 (commit 0a0ac32db68a9c2630a53f866c5eab280f1e427b)
- `jni` / `ffm`: 1.24.0-FFM-832268be93 (commit 832268be93f9a6b93ffcfeee067f9dd793dc4428) (`-Dbrotli4j.backend=jni` / `ffm`)
- Java: OpenJDK Runtime Environment Temurin-25.0.5+8 (build 25.0.5+8-LTS); host: Linux 6.8.0-149-generic x86_64, Intel(R) Core(TM) i5-8500 CPU @ 3.00GHz, 16 GB
- Run: `20261213T071047-18912-12994`, mode ALL, extra JMH arguments: `none`

Bars are relative to the worst result of their row. Labels show the value and the change versus `main`; negative is better. ★ marks the best result of a row.

![comparison-performance.svg](comparison-performance.svg)
![comparison-heap.svg](comparison-heap.svg)
![comparison-native.svg](comparison-native.svg)

Native allocation is estimated from async-profiler's `nativemem` samples during the measurement iterations. The profiler doesn't see `ffm`'s own `malloc` downcall: FFM calls libc's `malloc` directly, past the profiler's hook. Its size is exact (the out-parameter cells plus the input buffer per wrapper), so `ffm` values are the measured value plus that count, labelled `measured + FFM malloc`.

## Execution time

`faster` / `slower`: the difference exceeds both JMH error margins (99.9%); otherwise `same`.

| Case | main | jni | ffm | ffm vs jni | ffm vs main |
|---|---|---|---|---|---|
| createAndCloseEmptyStream | 0.881 ± 0.013 us/op | 0.841 ± 0.011 us/op | 0.418 ± 0.014 us/op | faster (-50.3%) | faster (-52.6%) |
| createAndCloseEmptyStreamOnFourThreads | 0.877 ± 0.006 us/op | 0.873 ± 0.018 us/op | 0.461 ± 0.028 us/op | faster (-47.2%) | faster (-47.4%) |
| createAndDestroyWrapper | 0.469 ± 0.021 us/op | 0.440 ± 0.002 us/op | 0.214 ± 0.006 us/op | faster (-51.4%) | faster (-54.4%) |
| createAndDestroyWrapperOnFourThreads | 0.421 ± 0.003 us/op | 0.426 ± 0.025 us/op | 0.220 ± 0.002 us/op | faster (-48.4%) | faster (-47.7%) |
