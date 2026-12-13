# DecoderStreamBufferSizeBenchmark — jdk-25-0-5

- `main`: 1.24.0-MAIN-0a0ac32db6 (commit 0a0ac32db68a9c2630a53f866c5eab280f1e427b)
- `jni` / `ffm`: 1.24.0-FFM-832268be93 (commit 832268be93f9a6b93ffcfeee067f9dd793dc4428) (`-Dbrotli4j.backend=jni` / `ffm`)
- Java: OpenJDK Runtime Environment Temurin-25.0.5+8 (build 25.0.5+8-LTS); host: Linux 6.8.0-149-generic x86_64, Intel(R) Core(TM) i5-8500 CPU @ 3.00GHz, 16 GB
- Run: `20261213T131140-56735-1703`, mode ALL, extra JMH arguments: `none`

Bars are relative to the worst result of their row. Labels show the value and the change versus `main`; negative is better. ★ marks the best result of a row.

![comparison-performance.svg](comparison-performance.svg)
![comparison-heap.svg](comparison-heap.svg)
![comparison-native.svg](comparison-native.svg)

Native allocation is estimated from async-profiler's `nativemem` samples during the measurement iterations. The profiler doesn't see `ffm`'s own `malloc` downcall: FFM calls libc's `malloc` directly, past the profiler's hook. Its size is exact (the out-parameter cells plus the input buffer per wrapper), so `ffm` values are the measured value plus that count, labelled `measured + FFM malloc`.

## Execution time

`faster` / `slower`: the difference exceeds both JMH error margins (99.9%); otherwise `same`.

| Case | main | jni | ffm | ffm vs jni | ffm vs main |
|---|---|---|---|---|---|
| decompressDataset · bufferSize=64 bytes | 476 ± 2.117 us/op | 469 ± 1.906 us/op | 448 ± 3.064 us/op | faster (-4.6%) | faster (-6.0%) |
| decompressDataset · bufferSize=512 bytes | 326 ± 0.630 us/op | 324 ± 1.744 us/op | 319 ± 2.035 us/op | faster (-1.5%) | faster (-2.0%) |
| decompressDataset · bufferSize=4096 bytes | 306 ± 1.402 us/op | 301 ± 0.894 us/op | 302 ± 1.320 us/op | same (+0.4%) | faster (-1.2%) |
| decompressDataset · bufferSize=16384 bytes | 303 ± 0.779 us/op | 298 ± 0.881 us/op | 297 ± 0.592 us/op | same (-0.2%) | faster (-1.9%) |
| decompressDataset · bufferSize=65536 bytes | 302 ± 0.603 us/op | 300 ± 0.922 us/op | 297 ± 1.153 us/op | faster (-1.0%) | faster (-1.6%) |
