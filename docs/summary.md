# Summary: ffm vs jni (execution time)

Latest run of each benchmark. Ratio < 1 means FFM is faster; verdicts use the JMH error margins.

| Benchmark | Cases | faster | same | slower | geometric mean ffm/jni | best | worst | Report |
|---|---|---|---|---|---|---|---|---|
| DecoderDictionaryBenchmark | 1 | 1 | 0 | 0 | 0.84 | 0.84 | 0.84 | [report](DecoderDictionaryBenchmark/20261213T152011-73561-18912/comparison.md) |
| DecoderLifecycleBenchmark | 4 | 4 | 0 | 0 | 0.55 | 0.51 | 0.59 | [report](DecoderLifecycleBenchmark/20261213T075736-24431-7033/comparison.md) |
| DecoderOneShotBenchmark | 6 | 6 | 0 | 0 | 0.86 | 0.59 | 0.99 | [report](DecoderOneShotBenchmark/20261213T100602-37167-23303/comparison.md) |
| DecoderOutputCapBenchmark | 4 | 4 | 0 | 0 | 0.75 | 0.42 | 0.99 | [report](DecoderOutputCapBenchmark/20261213T141001-64190-10940/comparison.md) |
| DecoderStreamBufferSizeBenchmark | 5 | 3 | 2 | 0 | 0.99 | 0.95 | 1.00 | [report](DecoderStreamBufferSizeBenchmark/20261213T131140-56735-1703/comparison.md) |
| EncoderDictionaryBenchmark | 2 | 1 | 1 | 0 | 0.98 | 0.96 | 0.99 | [report](EncoderDictionaryBenchmark/20261213T145644-70288-164/comparison.md) |
| EncoderLifecycleBenchmark | 4 | 4 | 0 | 0 | 0.51 | 0.49 | 0.53 | [report](EncoderLifecycleBenchmark/20261213T071047-18912-12994/comparison.md) |
| EncoderOneShotBenchmark | 12 | 5 | 7 | 0 | 0.97 | 0.91 | 1.00 | [report](EncoderOneShotBenchmark/20261213T084420-29991-21303/comparison.md) |
| EncoderStreamBufferSizeBenchmark | 10 | 8 | 2 | 0 | 0.98 | 0.94 | 1.00 | [report](EncoderStreamBufferSizeBenchmark/20261213T105639-43198-28719/comparison.md) |
| EncoderStreamFlushBenchmark | 6 | 3 | 3 | 0 | 0.99 | 0.96 | 1.01 | [report](EncoderStreamFlushBenchmark/20261213T122057-51477-32138/comparison.md) |
