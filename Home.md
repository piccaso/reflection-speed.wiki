```
|         Method | CollectionSize |            Mean |  Ratio |
|--------------- |--------------- |----------------:|-------:|
|         Direct |              1 |        359.5 ns |   1.00 |
|     FastMember |              1 |        508.8 ns |   1.41 |
| FastReflection |              1 |        604.4 ns |   1.67 |
|     Reflection |              1 |      1,259.2 ns |   3.47 |
|   OpenDelegate |              1 |      6,922.7 ns |  19.11 |
|         Lambda |              1 |    171,268.1 ns | 475.20 |
|                |                |                 |        |
|         Direct |           1000 |     48,130.2 ns |   1.00 |
| FastReflection |           1000 |     52,857.6 ns |   1.10 |
|   OpenDelegate |           1000 |     64,683.5 ns |   1.35 |
|     FastMember |           1000 |    100,133.3 ns |   2.09 |
|         Lambda |           1000 |    225,502.5 ns |   4.70 |
|     Reflection |           1000 |    284,295.6 ns |   5.91 |
|                |                |                 |        |
|         Direct |          10000 |    590,686.8 ns |   1.00 |
| FastReflection |          10000 |    614,698.8 ns |   1.04 |
|   OpenDelegate |          10000 |    666,370.5 ns |   1.13 |
|         Lambda |          10000 |    777,017.0 ns |   1.31 |
|     FastMember |          10000 |  1,105,153.1 ns |   1.87 |
|     Reflection |          10000 |  2,947,390.5 ns |   4.98 |
|                |                |                 |        |
|         Direct |         100000 | 18,090,513.1 ns |   1.00 |
| FastReflection |         100000 | 18,313,359.1 ns |   1.02 |
|   OpenDelegate |         100000 | 18,633,680.1 ns |   1.03 |
|         Lambda |         100000 | 19,709,929.1 ns |   1.09 |
|     FastMember |         100000 | 22,639,899.2 ns |   1.26 |
|     Reflection |         100000 | 40,795,098.0 ns |   2.27 |

```