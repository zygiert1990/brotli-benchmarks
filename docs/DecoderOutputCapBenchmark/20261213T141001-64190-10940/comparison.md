# DecoderOutputCapBenchmark — jdk-25-0-5

- `main`: 1.24.0-MAIN-0a0ac32db6 (commit 0a0ac32db68a9c2630a53f866c5eab280f1e427b)
- `jni` / `ffm`: 1.24.0-FFM-832268be93 (commit 832268be93f9a6b93ffcfeee067f9dd793dc4428) (`-Dbrotli4j.backend=jni` / `ffm`)
- Java: OpenJDK Runtime Environment Temurin-25.0.5+8 (build 25.0.5+8-LTS); host: Linux 6.8.0-149-generic x86_64, Intel(R) Core(TM) i5-8500 CPU @ 3.00GHz, 16 GB
- Run: `20261213T141001-64190-10940`, mode ALL, extra JMH arguments: `none`

Bars are relative to the worst result of their row. Labels show the value and the change versus `main`; negative is better. ★ marks the best result of a row.

![comparison-performance.svg](comparison-performance.svg)
![comparison-heap.svg](comparison-heap.svg)
![comparison-native.svg](comparison-native.svg)

Native allocation is estimated from async-profiler's `nativemem` samples during the measurement iterations. The profiler doesn't see `ffm`'s own `malloc` downcall: FFM calls libc's `malloc` directly, past the profiler's hook. Its size is exact (the out-parameter cells plus the input buffer per wrapper), so `ffm` values are the measured value plus that count, labelled `measured + FFM malloc`.

## Execution time

`faster` / `slower`: the difference exceeds both JMH error margins (99.9%); otherwise `same`.

| Case | main | jni | ffm | ffm vs jni | ffm vs main |
|---|---|---|---|---|---|
| decompressDataset · maxOutputChunkSize=64 bytes | 1,061 ± 2.826 us/op | 1,048 ± 5.224 us/op | 436 ± 3.595 us/op | faster (-58.4%) | faster (-58.9%) |
| decompressDataset · maxOutputChunkSize=512 bytes | 398 ± 1.320 us/op | 396 ± 0.908 us/op | 315 ± 1.564 us/op | faster (-20.5%) | faster (-20.9%) |
| decompressDataset · maxOutputChunkSize=4096 bytes | 316 ± 1.202 us/op | 310 ± 0.714 us/op | 301 ± 1.639 us/op | faster (-2.9%) | faster (-4.7%) |
| decompressDataset · maxOutputChunkSize=65536 bytes | 304 ± 0.700 us/op | 298 ± 0.682 us/op | 297 ± 0.755 us/op | faster (-0.5%) | faster (-2.3%) |
