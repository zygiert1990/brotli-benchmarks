# EncoderOneShotBenchmark — jdk-25-0-5

- `main`: 1.24.0-MAIN-0a0ac32db6 (commit 0a0ac32db68a9c2630a53f866c5eab280f1e427b)
- `jni` / `ffm`: 1.24.0-FFM-832268be93 (commit 832268be93f9a6b93ffcfeee067f9dd793dc4428) (`-Dbrotli4j.backend=jni` / `ffm`)
- Java: OpenJDK Runtime Environment Temurin-25.0.5+8 (build 25.0.5+8-LTS); host: Linux 6.8.0-149-generic x86_64, Intel(R) Core(TM) i5-8500 CPU @ 3.00GHz, 16 GB
- Run: `20261213T084420-29991-21303`, mode ALL, extra JMH arguments: `none`

Bars are relative to the worst result of their row. Labels show the value and the change versus `main`; negative is better. ★ marks the best result of a row.

![comparison-performance.svg](comparison-performance.svg)
![comparison-heap.svg](comparison-heap.svg)
![comparison-native.svg](comparison-native.svg)

Native allocation is estimated from async-profiler's `nativemem` samples during the measurement iterations. The profiler doesn't see `ffm`'s own `malloc` downcall: FFM calls libc's `malloc` directly, past the profiler's hook. Its size is exact (the out-parameter cells plus the input buffer per wrapper), so `ffm` values are the measured value plus that count, labelled `measured + FFM malloc`.

## Execution time

`faster` / `slower`: the difference exceeds both JMH error margins (99.9%); otherwise `same`.

| Case | main | jni | ffm | ffm vs jni | ffm vs main |
|---|---|---|---|---|---|
| compress · data=text, inputSize=256 bytes, quality=1 | 4.692 ± 0.031 us/op | 4.690 ± 0.020 us/op | 4.278 ± 0.073 us/op | faster (-8.8%) | faster (-8.8%) |
| compress · data=text, inputSize=256 bytes, quality=4 | 14.3 ± 0.149 us/op | 14.2 ± 0.105 us/op | 13.5 ± 0.057 us/op | faster (-4.9%) | faster (-5.4%) |
| compress · data=text, inputSize=16384 bytes, quality=1 | 34.3 ± 0.212 us/op | 35.1 ± 0.091 us/op | 34.4 ± 0.192 us/op | faster (-2.1%) | same (+0.1%) |
| compress · data=text, inputSize=16384 bytes, quality=4 | 170 ± 1.216 us/op | 164 ± 0.991 us/op | 164 ± 0.476 us/op | same (±0%) | faster (-3.4%) |
| compress · data=text, inputSize=131072 bytes, quality=1 | 289 ± 2.034 us/op | 290 ± 1.169 us/op | 288 ± 1.828 us/op | same (-0.6%) | same (-0.2%) |
| compress · data=text, inputSize=131072 bytes, quality=4 | 1,023 ± 3.305 us/op | 984 ± 4.087 us/op | 985 ± 2.573 us/op | same (+0.1%) | faster (-3.8%) |
| compress · data=random, inputSize=256 bytes, quality=1 | 7.455 ± 0.060 us/op | 7.270 ± 0.016 us/op | 6.796 ± 0.053 us/op | faster (-6.5%) | faster (-8.8%) |
| compress · data=random, inputSize=256 bytes, quality=4 | 15.6 ± 0.030 us/op | 15.6 ± 0.105 us/op | 15.0 ± 0.031 us/op | faster (-4.1%) | faster (-3.8%) |
| compress · data=random, inputSize=16384 bytes, quality=1 | 56.2 ± 0.184 us/op | 54.6 ± 0.230 us/op | 54.0 ± 0.477 us/op | same (-1.1%) | faster (-4.0%) |
| compress · data=random, inputSize=16384 bytes, quality=4 | 137 ± 1.862 us/op | 135 ± 0.661 us/op | 134 ± 0.869 us/op | same (-0.9%) | faster (-2.4%) |
| compress · data=random, inputSize=131072 bytes, quality=1 | 43.6 ± 0.541 us/op | 43.5 ± 1.065 us/op | 42.8 ± 0.533 us/op | same (-1.7%) | same (-1.9%) |
| compress · data=random, inputSize=131072 bytes, quality=4 | 193 ± 3.049 us/op | 194 ± 1.652 us/op | 193 ± 1.531 us/op | same (-0.6%) | same (±0%) |
