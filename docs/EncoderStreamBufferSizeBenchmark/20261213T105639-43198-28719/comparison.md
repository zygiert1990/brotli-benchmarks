# EncoderStreamBufferSizeBenchmark — jdk-25-0-5

- `main`: 1.24.0-MAIN-0a0ac32db6 (commit 0a0ac32db68a9c2630a53f866c5eab280f1e427b)
- `jni` / `ffm`: 1.24.0-FFM-832268be93 (commit 832268be93f9a6b93ffcfeee067f9dd793dc4428) (`-Dbrotli4j.backend=jni` / `ffm`)
- Java: OpenJDK Runtime Environment Temurin-25.0.5+8 (build 25.0.5+8-LTS); host: Linux 6.8.0-149-generic x86_64, Intel(R) Core(TM) i5-8500 CPU @ 3.00GHz, 16 GB
- Run: `20261213T105639-43198-28719`, mode ALL, extra JMH arguments: `none`

Bars are relative to the worst result of their row. Labels show the value and the change versus `main`; negative is better. ★ marks the best result of a row.

![comparison-performance.svg](comparison-performance.svg)
![comparison-heap.svg](comparison-heap.svg)
![comparison-native.svg](comparison-native.svg)

Native allocation is estimated from async-profiler's `nativemem` samples during the measurement iterations. The profiler doesn't see `ffm`'s own `malloc` downcall: FFM calls libc's `malloc` directly, past the profiler's hook. Its size is exact (the out-parameter cells plus the input buffer per wrapper), so `ffm` values are the measured value plus that count, labelled `measured + FFM malloc`.

## Execution time

`faster` / `slower`: the difference exceeds both JMH error margins (99.9%); otherwise `same`.

| Case | main | jni | ffm | ffm vs jni | ffm vs main |
|---|---|---|---|---|---|
| compressDataset · bufferSize=64 bytes, quality=1 | 14,594 ± 51.2 us/op | 14,524 ± 131 us/op | 13,667 ± 24.9 us/op | faster (-5.9%) | faster (-6.3%) |
| compressDataset · bufferSize=64 bytes, quality=4 | 1,991 ± 9.249 us/op | 1,917 ± 8.454 us/op | 1,794 ± 8.674 us/op | faster (-6.4%) | faster (-9.9%) |
| compressDataset · bufferSize=512 bytes, quality=1 | 3,845 ± 9.380 us/op | 3,834 ± 20.9 us/op | 3,722 ± 11.5 us/op | faster (-2.9%) | faster (-3.2%) |
| compressDataset · bufferSize=512 bytes, quality=4 | 1,718 ± 7.455 us/op | 1,658 ± 5.523 us/op | 1,634 ± 6.843 us/op | faster (-1.4%) | faster (-4.9%) |
| compressDataset · bufferSize=4096 bytes, quality=1 | 1,058 ± 5.481 us/op | 1,056 ± 1.927 us/op | 1,038 ± 4.184 us/op | faster (-1.6%) | faster (-1.8%) |
| compressDataset · bufferSize=4096 bytes, quality=4 | 1,683 ± 4.927 us/op | 1,615 ± 7.189 us/op | 1,602 ± 2.398 us/op | faster (-0.8%) | faster (-4.8%) |
| compressDataset · bufferSize=16384 bytes, quality=1 | 663 ± 1.309 us/op | 665 ± 2.289 us/op | 653 ± 2.155 us/op | faster (-1.8%) | faster (-1.5%) |
| compressDataset · bufferSize=16384 bytes, quality=4 | 1,684 ± 6.881 us/op | 1,612 ± 8.443 us/op | 1,609 ± 7.821 us/op | same (-0.2%) | faster (-4.5%) |
| compressDataset · bufferSize=65536 bytes, quality=1 | 508 ± 2.385 us/op | 504 ± 1.150 us/op | 500 ± 1.976 us/op | faster (-0.8%) | faster (-1.6%) |
| compressDataset · bufferSize=65536 bytes, quality=4 | 1,683 ± 8.228 us/op | 1,616 ± 10.6 us/op | 1,615 ± 5.235 us/op | same (-0.1%) | faster (-4.1%) |
