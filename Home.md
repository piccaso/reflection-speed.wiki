```
         Method | CollectionSize |               Mean |  Ratio 
--------------- |--------------- |--------------------|-------
         Direct |              1 |           364.1 ns |   1.00 
     FastMember |              1 |           492.0 ns |   1.35 
 FastReflection |              1 |           635.7 ns |   1.75 
     Reflection |              1 |         1,285.9 ns |   3.53 
   OpenDelegate |              1 |         7,592.9 ns |  20.85 
         Lambda |              1 |       251,733.8 ns | 691.37 
                |                |                    |        
         Direct |          10000 |       635,143.0 ns |   1.00 
 FastReflection |          10000 |       663,223.9 ns |   1.05 
   OpenDelegate |          10000 |       731,227.5 ns |   1.15 
         Lambda |          10000 |       972,990.1 ns |   1.53 
     FastMember |          10000 |     1,238,124.4 ns |   1.95 
     Reflection |          10000 |     3,036,873.3 ns |   4.78 
                |                |                    |        
 FastReflection |         100000 |    19,258,991.4 ns |   0.97 
   OpenDelegate |         100000 |    19,576,809.8 ns |   0.98 
         Direct |         100000 |    19,755,130.6 ns |   1.00 
         Lambda |         100000 |    21,739,238.4 ns |   1.10 
     FastMember |         100000 |    24,704,800.9 ns |   1.25 
     Reflection |         100000 |    44,202,691.4 ns |   2.24 
                |                |                    |        
         Lambda |       10000000 | 1,861,172,682.9 ns |   0.96 
 FastReflection |       10000000 | 1,873,096,271.6 ns |   0.96 
         Direct |       10000000 | 1,908,372,344.4 ns |   1.00 
   OpenDelegate |       10000000 | 1,920,566,218.2 ns |   0.99 
     FastMember |       10000000 | 2,329,779,574.4 ns |   1.20 
     Reflection |       10000000 | 4,229,529,278.8 ns |   2.17 

```