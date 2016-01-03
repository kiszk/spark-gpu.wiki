### Local
Our Spark implementation comes with one sample program for now. Scala example is in the examples/src/main directory. To run the Scala sample program, use bin/run-example <class> [params] in the top-level Spark directory. (Behind the scenes, this invokes the more general spark-submit script for launching applications). For example,

    ./bin/run-example SparkGPUPi 10
    MASTER='local[2]' ./bin/run-example SparkGPULR 16 1600 100 5

You can also run Spark interactively through a modified version of the Scala shell. This is a great way to learn the framework.

    ./bin/spark-shell --master local[2]

This is mostly equal to the original Spark steps at [here](http://spark.apache.org/docs/latest/). The most of descriptions of this page are borrowed from [here](http://spark.apache.org/docs/latest/) to show small size of differences to execute Spark programs.

### AWS EC2
We updated `spark-ec2` script, located in Spark's `ec2` directory, allows you to use GPU with our Spark on Amazon EC2. Most of operations are similar to the original `spark-ec2`, as described [here](http://spark.apache.org/docs/latest/ec2-scripts.html#pausing-and-restarting-clusters).

#### Before You Start
* Create an Amazon EC2 key pair for yourself from the [AWS console](http://aws.amazon.com/console/) clicking Key Pairs on the left sidebar, and creating and downloading a key.
* Get your Amazon EC2 access Key ID and secret access key from the [AWS homepage](http://aws.amazon.com/) by clicking Account > Security Credentials > Access Credentials.
** Details are [here](http://spark.apache.org/docs/latest/ec2-scripts.html#before-you-start)

#### Launching a Cluster 
* Go into the ec2 directory in the release of Spark you downloaded.
    bash export AWS_SECRET_ACCESS_KEY=AaBbCcDdEeFGgHhIiJjKkLlMmNnOoPpQqRrSsTtU export
    AWS_ACCESS_KEY_ID=ABCDEFG1234567890123 ./spark-ec2 --key-pair=awskey --identity-file=awskey.pem --region=us-east-1 --spot-price 0.1 -s 1 launch gpu-spark-cluster 

#### Running Applications

#### Termiating Applications


