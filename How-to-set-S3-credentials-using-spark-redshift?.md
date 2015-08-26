Hi all,

Asking for help!

Before using spark-redshift,I insert data to redshift via jdbc.But its speed is too low and to low with more data. So I decided to use spark-redshift via spark.There was a question after I launched spark cluster as below:

**Exception in thread "main" java.lang.IllegalArgumentException:AWS Access Key ID and Secret Access Key must be specified as username or password (respectively) of a se URL, or by seeting fs.s3.awsAccessKeyId or fs.s3.awsSecretAssessKey properties (respectively).**
    **at org.apache.hadoop.fs.s3.s3Credentials.initialize(S3Credentials.java:70)**
    **...**

I have set the values of aws_access_key_id and aws_secret_access_key like  this:

    `val defaultParams: Map[String, String] = Map(`
      `"url" -> "jdbc:redshift://dplatform-demo.ckawuvrbci3.us-west-2.redshift.amazonaws.com:5439/metasearch?user=root&password=Derby2015",`
      `"tempdir" -> "s3://s3-derbymapreduce-tokyo/redshift-temp",`
      `"dbtable" -> "hotelDim",`
      `"aws_access_key_id" -> "sdsxxxxxxxxdsdsds",`
      `"aws_secret_access_key" -> "qn131dsdwrrewrwIPjfzC9XM0wvv7EZLfx8jt9"）`
    `hotelDF.write.format("com.databricks.spark.redshift").options(defaultParams).mode("overwrite").save()`

I had even create a s3 credential file in ~/.aws/credential with key and secret on each spark node,but this question still happened. why? 

Could somebody point out what wrong is.

* My develop env:
* centos 6.5
* jdk7-u79
* scala-2.10.4
* spark-1.4.1(integrated cdh5.4.4)
* spark cluser includes 1 master and 2 slaves
* exacutor memory:1g
