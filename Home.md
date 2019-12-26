## Reference
https://kafka.apache.org/documentation/#gettingStarted
## Key Points
*  Kafka is a combination of both queuing and publish-subscribe messaging concepts
** Queuing - Divide processing of message across multiple processes of consumer group
** pub-sub - Same message is delivered to multiple consumer groups
* Topics in Kafka are always multi-subscriber i.e. zero to many consumers for a topic
* A topic has one or more partition
* A partition has an ordered, immutable sequence of records
* Each record in a partition has a sequential id number called the offset that uniquely identifies each record within the partition
* The Kafka cluster durably persists all published records—whether or not they have been consumed—using a configurable retention period. 
* The only metadata retained on a per-consumer basis is the offset or position of that consumer in the log. This acts as a watermark for last read record for each consumer
* Consumers label themselves with a consumer group name, and each record published to a topic is delivered to one consumer instance within each subscribing consumer group