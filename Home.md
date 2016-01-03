# Welcome to the spark-gpu wiki!

This is a prototype of Apache Spark to effectively store partition data in a column-based RDD in an array format. The motivation is to accelerate Spark workloads by using GPU and SIMD in Apache Spark 
Original Apache Spark keeps data as Scala sequence for each row on Java heap. This prototype keeps data as a contiguous array for each column on off-heap.

You can see our current performance improvement (more than 3x) at [benchmark section](http://github.com/kiszk/spark-gpu/wiki/Benchmark).

Current version has several limitations
* support only x86_64 and ppc64le
 * support OpenJDK and IBM JDK
* Support only NVIDIA GPU with CUDA (we confirmed with CUDA 7.0)
 * support CUDA 7.0 and 7.5 (should work with CUDA 6.0 and 6.5)
* support scalar variables in primitive scalar types and an primitive array in RDD
* support a new column format for map and reduce functions

Future plan
* Generate GPU and SIMD code from a Spark application program
 * Now, a programmer has to provide CUDA function for GPU kernels in Spark functions

#### [Downloads](http://github.com/kiszk/spark-gpu/wiki/Downloads)
#### [How to build](http://github.com/kiszk/spark-gpu/wiki/How To Build)
#### [How to run (local or EC2)](https://github.com/kiszk/spark-gpu/wiki/How-to-run-(local-or-AWS-EC2))
#### [Benchmark](http://github.com/kiszk/spark-gpu/wiki/Benchmark)
