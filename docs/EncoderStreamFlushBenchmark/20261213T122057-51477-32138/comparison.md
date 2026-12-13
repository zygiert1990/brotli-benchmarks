# EncoderStreamFlushBenchmark — jdk-25-0-5

- `main`: 1.24.0-MAIN-0a0ac32db6 (commit 0a0ac32db68a9c2630a53f866c5eab280f1e427b)
- `jni` / `ffm`: 1.24.0-FFM-832268be93 (commit 832268be93f9a6b93ffcfeee067f9dd793dc4428) (`-Dbrotli4j.backend=jni` / `ffm`)
- Java: OpenJDK Runtime Environment Temurin-25.0.5+8 (build 25.0.5+8-LTS); host: Linux 6.8.0-149-generic x86_64, Intel(R) Core(TM) i5-8500 CPU @ 3.00GHz, 16 GB
- Run: `20261213T122057-51477-32138`, mode ALL, extra JMH arguments: `none`

Bars are relative to the worst result of their row. Labels show the value and the change versus `main`; negative is better. ★ marks the best result of a row.

![comparison-performance.svg](comparison-performance.svg)
![comparison-heap.svg](comparison-heap.svg)
![comparison-native.svg](comparison-native.svg)

Native allocation is estimated from async-profiler's `nativemem` samples during the measurement iterations. The profiler doesn't see `ffm`'s own `malloc` downcall: FFM calls libc's `malloc` directly, past the profiler's hook. Its size is exact (the out-parameter cells plus the input buffer per wrapper), so `ffm` values are the measured value plus that count, labelled `measured + FFM malloc`.

## Execution time

`faster` / `slower`: the difference exceeds both JMH error margins (99.9%); otherwise `same`.

| Case | main | jni | ffm | ffm vs jni | ffm vs main |
|---|---|---|---|---|---|
| flushEveryMessage · messageSize=64 bytes | 23,671 ± 164 us/op | 23,344 ± 60.1 us/op | 22,437 ± 103 us/op | faster (-3.9%) | faster (-5.2%) |
| flushEveryMessage · messageSize=512 bytes | 6,952 ± 14.4 us/op | 6,835 ± 12.1 us/op | 6,662 ± 25.3 us/op | faster (-2.5%) | faster (-4.2%) |
| flushEveryMessage · messageSize=4096 bytes | 2,910 ± 13.7 us/op | 2,843 ± 10.9 us/op | 2,799 ± 12.7 us/op | faster (-1.5%) | faster (-3.8%) |
| writeMessagesBuffered · messageSize=64 bytes | 1,710 ± 7.264 us/op | 1,642 ± 11.1 us/op | 1,645 ± 7.776 us/op | same (+0.2%) | faster (-3.8%) |
| writeMessagesBuffered · messageSize=512 bytes | 1,688 ± 5.844 us/op | 1,611 ± 4.942 us/op | 1,612 ± 4.580 us/op | same (+0.1%) | faster (-4.5%) |
| writeMessagesBuffered · messageSize=4096 bytes | 1,686 ± 8.365 us/op | 1,609 ± 8.709 us/op | 1,617 ± 8.976 us/op | same (+0.5%) | faster (-4.1%) |
