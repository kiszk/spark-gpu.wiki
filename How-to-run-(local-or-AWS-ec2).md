Our Spark implementation comes with one sample program for now. Scala example is in the examples/src/main directory. To run the Scala sample program, use bin/run-example <class> [params] in the top-level Spark directory. (Behind the scenes, this invokes the more general spark-submit script for launching applications). For example,

    ./bin/run-example SparkGPUPi 10

You can also run Spark interactively through a modified version of the Scala shell. This is a great way to learn the framework.

    ./bin/spark-shell --master local[2]

This is mostly equal to the original Spark steps at [here](http://spark.apache.org/docs/latest/). The most of descriptions of this page are borrowed from [here](http://spark.apache.org/docs/latest/) to show small size of differences to execute Spark programs.