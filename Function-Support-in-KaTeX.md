#spark.master=spark://172.31.128.1:7077 
spark.master=local[*]
spark.app.name=StreamingLiveBookingSparkJob
spark.streaming.batch.duration=30
spark.cassandra.connection.host=172.16.5.30
spark.cassandra.connection.port=9042

spark.app.cassandra.batch.size=100
spark.app.cassandra.pool.min.connectionsperhost.local=4
spark.app.cassandra.pool.max.connectionsperhost.local=10
spark.app.cassandra.pool.min.connectionsperhost.remote=2
spark.app.cassandra.pool.mix.connectionsperhost.remote=4
spark.app.cassandra.pool.local.max.request=32768
spark.app.cassandra.pool.remote.max.request=2000

spark.cassandra.input.fetch.size_in_rows=5000
spark.cassandra.output.batch.size.rows=5000
spark.cassandra.connection.connections_per_executor_max=10

#spark.dynamicAllocation.enabled=true
#spark.shuffle.service.enabled=true
spark.streaming.backpressure.enabled=true
#spark.streaming.receiver.maxRate=1
#spark.streaming.kafka.maxRatePerPartition=1
spark.app.booking.stream.partition=16

#spark.serializer=org.apache.spark.serializer.KryoSerializer
#spark.kryo.classesToRegister=uk.co.jcdecaux.streaming.booking.dto.FrameDTO,uk.co.jcdecaux.streaming.booking.dto.FutureBookingDTO,uk.co.jcdecaux.streaming.booking.entity.Asset,uk.co.jcdecaux.streaming.booking.entity.BookingModel,uk.co.jcdecaux.streaming.booking.entity.BookingModelKey,uk.co.jcdecaux.streaming.booking.entity.CrefPartition,uk.co.jcdecaux.streaming.booking.entity.DayFutureBooking,uk.co.jcdecaux.streaming.booking.entity.DayJoinFutureBooking,uk.co.jcdecaux.streaming.booking.entity.DBBookingKinesis,uk.co.jcdecaux.streaming.booking.entity.Fcode,uk.co.jcdecaux.streaming.booking.entity.FutureBooking,uk.co.jcdecaux.streaming.booking.entity.JoinFutureBooking,uk.co.jcdecaux.streaming.booking.entity.JoinBookingModel,uk.co.jcdecaux.streaming.booking.entity.MapIrefToCref

spark.eventLog.enabled=true
spark.eventLog.dir=D:\\SparkHistory

#Checkpoint directory
spark.checkpoint.directory=D:\\checkpoint\\booking

# Data Link properties (Kinesis and S3)
spark.app.bookingsync.s3.bucket.name.1=viooh-smartbrics-bookings
spark.app.bookingsync.s3.bucket.name.50=viooh-smartbrics-bookings
spark.app.amazon.stream=smartbrics-bookings-local
spark.app.amazon.kinesis.endpoint=https://kinesis.eu-west-1.amazonaws.com
spark.app.amazon.kinesis.appname=BookingKinesis-dev2
spark.streaming.kinesis.retry.waitTime=500ms
spark.streaming.kinesis.retry.maxAttempts=10



#Environment id to identify country(Comma separated)
spark.app.country.evnid=1,50
spark.app.country.1=UK
spark.app.country.16=FI
spark.app.country.50=US
spark.app.environment=DEV

# Define all environment schemas tailing with envid 
spark.app.bookingsync.ccp.model.cassandra.schema.uk=uk_booking
spark.app.bookingsync.ccp.model.cassandra.schema.fi=fi_booking
spark.app.bookingsync.ccp.model.cassandra.schema.us=us_booking
spark.app.bookingsync.ccp.model.cassandra.table=ccp_camp_by_hour
spark.app.bookingsync.model.cref.fcode.to.iref.cassandra.table=map_cref_fcode_to_iref

spark.app.query.model.cassandra.schema.uk=uk_booking
spark.app.query.model.cassandra.schema.fi=fi_booking
spark.app.query.model.cassandra.schema.us=us_booking
spark.app.query.model.cassandra.table=ccd_camp_by_hour

spark.app.bookingSync.day.model.cassandra.schema.uk=uk_booking
spark.app.bookingSync.day.model.cassandra.schema.fi=fi_booking
spark.app.bookingSync.day.model.cassandra.schema.us=us_booking
spark.app.bookingSync.day.model.cassandra.table=ccd_camp_frame_by_day

spark.app.bookingSync.booking.model.cassandra.schema.uk=uk_booking
spark.app.bookingSync.booking.model.cassandra.schema.fi=fi_booking
spark.app.bookingSync.booking.model.cassandra.schema.us=us_booking
spark.app.bookingSync.booking.model.cassandra.table=ccd_camp_booking_by_day

spark.app.active.frames.cassandra.schema.uk=uk_route_informations
spark.app.active.frames.cassandra.schema.fi=route_informations
spark.app.active.frames.cassandra.schema.us=us_route_informations
spark.app.active.frames.cassandra.table=activeframesperday

spark.app.kinesis.booking.cassandra.schema.uk=uk_booking
spark.app.kinesis.booking.cassandra.schema.fi=fi_booking
spark.app.kinesis.booking.cassandra.schema.us=us_booking
spark.app.kinesis.booking.cassandra.table=kinesis_booking_by_campaign



spark.app.fi.start.offset=8
spark.app.fi.end.offset=24

spark.executor.memory=8g
spark.executor.cores=4
spark.executor.Instances=4

spark.app.bookingsync.bucket=0,1,2,3,4
spark.app.campaign.cancel.status=Cancelled
spark.app.campaign.confirmed.status=CONFIRMED


#List of digital product format's file hdfs location
spark.app.product.format.code.csv.path.uk=D:\\Backups\\Props_local\\uk_product_format.csv
spark.app.product.format.code.csv.path.fi=D:\\Backups\\Props_local\\fi_product_format.csv
spark.app.product.format.code.csv.path.us=D:\\Backups\\Props_local\\us_product_format.csv

spark.app.frames.exclusion.csv.path.uk=D:\\Backups\\Props_local\\exclusion.csv
spark.app.frames.exclusion.csv.path.us=D:\\Backups\\Props_local\\us_exclusion.csv

spark.app.audience.category.mapping.csv.path.uk=D:\\Repository\\uk-booking-spark\\uk-booking-spark-parent\\uk-booking-spark-job\\uk_audience_category.csv
spark.app.audience.category.mapping.csv.path.us=D:\\Repository\\uk-booking-spark\\uk-booking-spark-parent\\uk-booking-spark-job\\us_audience_category.csv

spark.app.timzone.uk=Europe/London
spark.app.timzone.fi=Europe/London
spark.app.timzone.us=America/Chicago

## Attained audience capping
## default will be user if you will not define country specific capping
spark.app.capped.value.default=110
spark.app.capped.value.uk=110
spark.app.capped.value.us=100


spark.app.ccd.camp.booking.day.markcode.delimiter=|



# History feature
spark.app.query.model.cassandra.version.schema.uk=uk_campaign_history
spark.app.query.model.cassandra.version.schema.fi=fi_campaign_history
spark.app.query.model.cassandra.version.schema.us=us_campaign_history
spark.app.query.model.cassandra.version.table=campaign_version
spark.app.query.model.cassandra.history.table=campaign_hourly_historical

spark.app.booking.start.year=2018
spark.app.booking.start.month=01
spark.app.booking.start.day=01

spark.app.booking.end.year=2018
spark.app.booking.end.month=09
spark.app.booking.end.day=30


spark.cassandra.output.consistency.level=ONE


# Data Link properties (KafkaProperties)
#spark.app.datalink.group.id=local-group-20180323
#spark.app.datalink.bootstrap.servers=localhost:9092
#spark.app.datalink.value.deserializer=io.confluent.kafka.serializers.KafkaAvroDeserializer
#spark.app.datalink.key.deserializer=org.apache.kafka.common.serialization.StringDeserializer
#spark.app.datalink.schema.registry.url=http://localhost:8081
#spark.app.datalink.auto.offset.reset=earliest
#spark.app.datalink.specific.avro.reader=true


#Impression calculation
#spark.app.impression.calc.cstar.uk.contact.points=172.16.5.30
#spark.app.impression.calc.cstar.uk.username=
#spark.app.impression.calc.cstar.uk.password=
#spark.app.impression.calc.cstar.uk.keyspace=uk_audience
#spark.app.impression.calc.cstar.uk.table=audience_by_frame_category
#spark.app.impression.calc.cstar.uk.version=2701


#spark.app.impression.calc.cstar.fi.contact.points=172.16.5.30
#spark.app.impression.calc.cstar.fi.username=
#spark.app.impression.calc.cstar.fi.password=
#spark.app.impression.calc.cstar.fi.keyspace=fi_audience
#spark.app.impression.calc.cstar.fi.table=audience_by_frame
#spark.app.impression.calc.cstar.fi.version=2403


#spark.kryo.classesToRegister=

# Enable ConsoleSink for all instances by class name
#spark.metrics.conf.*.sink.console.class=org.apache.spark.metrics.sink.ConsoleSink

# Polling period for the ConsoleSink
#spark.metrics.conf.*.sink.console.period=10
# Unit of the polling period for the ConsoleSink
#spark.metrics.conf.*.sink.console.unit=seconds

# Polling period for the ConsoleSink specific for the master instance
#spark.metrics.conf.master.sink.console.period=15
# Unit of the polling period for the ConsoleSink specific for the master
# instance
#spark.metrics.conf.master.sink.console.unit=seconds

# Enable CsvSink for all instances by class name
#spark.metrics.conf.*.sink.csv.class=org.apache.spark.metrics.sink.CsvSink

# Polling period for the CsvSink
#spark.metrics.conf.*.sink.csv.period=1
# Unit of the polling period for the CsvSink
#spark.metrics.conf.*.sink.csv.unit=minutes

# Polling directory for CsvSink
#spark.metrics.conf.*.sink.csv.directory=/tmp/uttam/

# Polling period for the CsvSink specific for the worker instance
#spark.metrics.conf.worker.sink.csv.period=1
# Unit of the polling period for the CsvSink specific for the worker instance
#spark.metrics.conf.worker.sink.csv.unit=minutes

# Enable Slf4jSink for all instances by class name
#spark.metrics.conf.*.sink.slf4j.class=org.apache.spark.metrics.sink.Slf4jSink

# Polling period for the Slf4JSink
#spark.metrics.conf.*.sink.slf4j.period=1
# Unit of the polling period for the Slf4jSink
#spark.metrics.conf.*.sink.slf4j.unit=minutes

# Enable JvmSource for instance master, worker, driver and executor
#spark.metrics.conf.master.source.jvm.class=org.apache.spark.metrics.source.JvmSource

#spark.metrics.conf.worker.source.jvm.class=org.apache.spark.metrics.source.JvmSource