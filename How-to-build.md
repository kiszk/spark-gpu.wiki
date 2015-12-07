# How to build

This is a page to describe how to build Spark Array-Based RDD version.

## How to build
    $ git clone git@github.com:kiszk/spark-gpu.git
    $ git clone git@github.com:MysterionRise/mavenized-jcuda.git
    $ edit mavenized-jcuda/pom.xml
      <jcuda.version>0.7.0a</jcuda.version>  // set CUDA version (e.g. 0.7.0a, 0.7.5, ...)
    $ cd mavenized-jcuda && mvn install && cd ..
    // if you use ppc64le platform, could you please apply the following workround to nailgun
      $ edit spark-gpu/build/zinc*/bin/nailgun
        add '*ppc*)  platform="unknown" ;;' after '*darwin*) platform="darwin32" ;;'
    $ cd spark-gpu && git checkout dev && cd gpudev/util
    $ export JAVA_HOME=<YOUR JAVA HOME>  // e.g. JAVA_HOME=/usr/lib/jvm/java-8-openjdk-ppc64el
    $ ./compile.sh clean package install

## How to run test suites
    $ cd gpudev/util
    $ ./testcore.sh -Dtest=none -DwildcardSuites=org.apache.spark.cuda.CUDAFunctionSuite // CUDA test set
    $ ./testdev.sh   // smaller test sets
    $ ./testcore.sh  // larger test sets

## How to build a distribution
    $ ./make_distribution.sh -Dscala-2.11 -Phadoop2.4 -Pyarn && cd gpudev/util && ./embedjcudalib.sh && cd ../..