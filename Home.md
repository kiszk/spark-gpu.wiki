# Welcome to the spark-gpu wiki!

This is a page to describe how to build Spark Array-Based RDD version.

## How to build
    $ git clone git@github.com:MysterionRise/mavenized-jcuda.git
    $ cd mavenized-jcuda && mvn install && cd ..
    $ git clone git@github.rtp.raleigh.ibm.com:sparkresearch/gpu.git
    $ cd gpu && git checkout -b dev origin/dev && cd gpudev/util
    $ setenv JAVA_HOME=<YOUR JAVA HOME>  // JAVA_HOME=/usr/lib/jvm/java-8-openjdk-ppc64el
    $ ./compile.sh clean package install

## How to run test suites
    $ cd gpudev/util
    $ ./testcore.sh -Dtest=none -DwildcardSuites=org.apache.spark.cuda.CUDAKernelSuite
    $ ./testcore.sh  // smaller test sets
    $ ./testdev.sh   // largerr test sets

## How to build a distribution
    $ ./make_distribution.sh -Dscala-2.11
    $ cd gpudev/util && ./embedjcudalib.sh && cd ../..