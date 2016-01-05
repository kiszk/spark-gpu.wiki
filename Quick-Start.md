### QUICK START

#### Install Spark-gpu

```
$ wget https://s3.amazonaws.com/spark-gpu-public/spark-gpu-latest-bin-hadoop2.4.tgz && tar xf spark-gpu-latest-bin-hadoop2.4.tgz && cd spark-gpu
```

#### Run a sample program for GPU (Logistic regression 

```
$ LD_LIBRARY_PATH=/usr/local/cuda/lib64 MASTER='local[2]' ./bin/run-example SparkGPULR 8 3200 32 5
```