Welcome to the spark_query_executor_for_hive wiki!
### export SPARK_MAJOR_VERSION=2
### Access hive table from spark-shell
### Start Spark2 Thrift Server from Ambari

scala> hiveContext.sql("select * from xademo.call_detail_records").show();
scala> hiveContext.sql("select count(1) from xademo.call_detail_records").show();
scala> hiveContext.sql("create table avdb.cdr as select * from xademo.call_detail_records where 1=2").show();
scala> hiveContext.sql("insert into avdb.cdr select * from xademo.call_detail_records").show();
scala> hiveContext.sql("select * from avdb.cdr").show();

## HDFS location
hdfs://sandbox.hortonworks.com:8020/user/spark/
HiveContext: default warehouse location is /user/hive/warehouse
