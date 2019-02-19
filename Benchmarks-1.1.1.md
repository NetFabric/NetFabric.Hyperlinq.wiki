``` ini

BenchmarkDotNet=v0.11.4, OS=macOS High Sierra 10.13.6 (17G5019) [Darwin 17.7.0]
Intel Core i5-7360U CPU 2.30GHz (Kaby Lake), 1 CPU, 4 logical and 2 physical cores
.NET Core SDK=2.1.403
  [Host]     : .NET Core 2.1.6 (CoreCLR 4.6.27019.06, CoreFX 4.6.27019.05), 64bit RyuJIT
  DefaultJob : .NET Core 2.1.6 (CoreCLR 4.6.27019.06, CoreFX 4.6.27019.05), 64bit RyuJIT


```

## Generation Operations

|                             Method |       Categories | Count |           Mean |       Error |      StdDev |         Median | Ratio | Gen 0/1k Op | Gen 1/1k Op | Gen 2/1k Op | Allocated Memory/Op |
|----------------------------------- |----------------- |------ |---------------:|------------:|------------:|---------------:|------:|------------:|------------:|------------:|--------------------:|
|                         **Linq_Range** |            **Range** |     **0** |      **8.8504 ns** |   **0.0887 ns** |   **0.0830 ns** |      **8.8396 ns** |  **1.00** |           **-** |           **-** |           **-** |                   **-** |
|            Hyperlinq_Range_ForEach |            Range |     0 |     13.7638 ns |   0.0491 ns |   0.0436 ns |     13.7560 ns |  1.56 |           - |           - |           - |                   - |
|                Hyperlinq_Range_For |            Range |     0 |      7.2962 ns |   0.0303 ns |   0.0283 ns |      7.2891 ns |  0.82 |           - |           - |           - |                   - |
|                                    |                  |       |                |             |             |                |       |             |             |             |                     |
|                        Linq_Repeat |           Repeat |     0 |      8.8767 ns |   0.0264 ns |   0.0234 ns |      8.8757 ns |  1.00 |           - |           - |           - |                   - |
|           Hyperlinq_Repeat_ForEach |           Repeat |     0 |     13.3687 ns |   0.0710 ns |   0.0629 ns |     13.3676 ns |  1.51 |           - |           - |           - |                   - |
|               Hyperlinq_Repeat_For |           Repeat |     0 |      7.0115 ns |   0.0172 ns |   0.0143 ns |      7.0114 ns |  0.79 |           - |           - |           - |                   - |
|                                    |                  |       |                |             |             |                |       |             |             |             |                     |
|                          Ix_Repeat | RepeatInfinitely |     0 |     15.4420 ns |   0.1236 ns |   0.1096 ns |     15.4248 ns |  1.00 |      0.0190 |           - |           - |                40 B |
| Hyperlinq_RepeatInfinitely_ForEach | RepeatInfinitely |     0 |      0.2709 ns |   0.0060 ns |   0.0053 ns |      0.2700 ns |  0.02 |           - |           - |           - |                   - |
|     Hyperlinq_RepeatInfinitely_For | RepeatInfinitely |     0 |      0.3187 ns |   0.0081 ns |   0.0068 ns |      0.3169 ns |  0.02 |           - |           - |           - |                   - |
|                                    |                  |       |                |             |             |                |       |             |             |             |                     |
|                          Ix_Create |           Create |     0 |     29.2207 ns |   0.1244 ns |   0.1039 ns |     29.1888 ns |  1.00 |      0.0533 |           - |           - |               112 B |
|           Hyperlinq_Create_ForEach |           Create |     0 |     16.2871 ns |   0.2966 ns |   0.2630 ns |     16.1772 ns |  0.56 |      0.0305 |           - |           - |                64 B |
|                                    |                  |       |                |             |             |                |       |             |             |             |                     |
|                         **Linq_Range** |            **Range** |   **100** |    **544.6664 ns** |   **1.8520 ns** |   **1.6418 ns** |    **544.2420 ns** |  **1.00** |      **0.0181** |           **-** |           **-** |                **40 B** |
|            Hyperlinq_Range_ForEach |            Range |   100 |    186.1673 ns |   0.7419 ns |   0.6577 ns |    185.9837 ns |  0.34 |           - |           - |           - |                   - |
|                Hyperlinq_Range_For |            Range |   100 |     70.1087 ns |   0.4714 ns |   0.3936 ns |     69.9833 ns |  0.13 |           - |           - |           - |                   - |
|                                    |                  |       |                |             |             |                |       |             |             |             |                     |
|                        Linq_Repeat |           Repeat |   100 |    537.0664 ns |   3.4533 ns |   3.0613 ns |    535.5757 ns |  1.00 |      0.0143 |           - |           - |                32 B |
|           Hyperlinq_Repeat_ForEach |           Repeat |   100 |    170.3688 ns |   0.3061 ns |   0.2714 ns |    170.3821 ns |  0.32 |           - |           - |           - |                   - |
|               Hyperlinq_Repeat_For |           Repeat |   100 |     64.6486 ns |   0.1328 ns |   0.1037 ns |     64.6342 ns |  0.12 |           - |           - |           - |                   - |
|                                    |                  |       |                |             |             |                |       |             |             |             |                     |
|                          Ix_Repeat | RepeatInfinitely |   100 |    571.0407 ns |  12.5611 ns |  20.6383 ns |    560.2522 ns |  1.00 |      0.0181 |           - |           - |                40 B |
| Hyperlinq_RepeatInfinitely_ForEach | RepeatInfinitely |   100 |     36.7499 ns |   0.1025 ns |   0.0959 ns |     36.7363 ns |  0.06 |           - |           - |           - |                   - |
|     Hyperlinq_RepeatInfinitely_For | RepeatInfinitely |   100 |     36.7917 ns |   0.1401 ns |   0.1242 ns |     36.7369 ns |  0.06 |           - |           - |           - |                   - |
|                                    |                  |       |                |             |             |                |       |             |             |             |                     |
|                          Ix_Create |           Create |   100 |    662.9561 ns |   2.9850 ns |   2.6462 ns |    662.6393 ns |  1.00 |      0.0525 |           - |           - |               112 B |
|           Hyperlinq_Create_ForEach |           Create |   100 |    178.7698 ns |   0.9374 ns |   0.8309 ns |    178.4318 ns |  0.27 |      0.0303 |           - |           - |                64 B |
|                                    |                  |       |                |             |             |                |       |             |             |             |                     |
|                         **Linq_Range** |            **Range** | **10000** | **50,622.5678 ns** | **227.1916 ns** | **212.5151 ns** | **50,534.4595 ns** |  **1.00** |           **-** |           **-** |           **-** |                **40 B** |
|            Hyperlinq_Range_ForEach |            Range | 10000 | 16,209.7722 ns |  91.9683 ns |  86.0272 ns | 16,174.5818 ns |  0.32 |           - |           - |           - |                   - |
|                Hyperlinq_Range_For |            Range | 10000 |  5,641.1902 ns |  42.5666 ns |  39.8168 ns |  5,623.1126 ns |  0.11 |           - |           - |           - |                   - |
|                                    |                  |       |                |             |             |                |       |             |             |             |                     |
|                        Linq_Repeat |           Repeat | 10000 | 50,647.1173 ns | 328.2006 ns | 290.9413 ns | 50,481.8269 ns |  1.00 |           - |           - |           - |                32 B |
|           Hyperlinq_Repeat_ForEach |           Repeat | 10000 | 14,689.9030 ns |  36.7372 ns |  34.3640 ns | 14,673.1543 ns |  0.29 |           - |           - |           - |                   - |
|               Hyperlinq_Repeat_For |           Repeat | 10000 |  5,617.2910 ns |  21.5613 ns |  18.0047 ns |  5,609.9510 ns |  0.11 |           - |           - |           - |                   - |
|                                    |                  |       |                |             |             |                |       |             |             |             |                     |
|                          Ix_Repeat | RepeatInfinitely | 10000 | 53,309.7202 ns | 236.4161 ns | 221.1438 ns | 53,220.4720 ns |  1.00 |           - |           - |           - |                40 B |
| Hyperlinq_RepeatInfinitely_ForEach | RepeatInfinitely | 10000 |  2,836.3485 ns |  21.6491 ns |  18.0780 ns |  2,830.6941 ns |  0.05 |           - |           - |           - |                   - |
|     Hyperlinq_RepeatInfinitely_For | RepeatInfinitely | 10000 |  2,828.9890 ns |  10.0423 ns |   8.9022 ns |  2,830.1230 ns |  0.05 |           - |           - |           - |                   - |
|                                    |                  |       |                |             |             |                |       |             |             |             |                     |
|                          Ix_Create |           Create | 10000 | 62,162.8537 ns | 487.0331 ns | 455.5710 ns | 62,002.9923 ns |  1.00 |           - |           - |           - |               112 B |
|           Hyperlinq_Create_ForEach |           Create | 10000 | 14,717.1853 ns |  16.4558 ns |  13.7413 ns | 14,716.7012 ns |  0.24 |      0.0153 |           - |           - |                64 B |
