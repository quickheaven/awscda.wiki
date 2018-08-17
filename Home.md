Welcome to the awscda wiki!

## Dynamo DB
1. You will be given 256 tables per account
1. Only 5 local secondary index and 5 global secondary index per table
1. Minimum through output is 100 for both write and read.
1. Item size is 400 Kb.
1. BatchGetitem returns 100 item up to maximum of 16 MB.
1. BatchWriteitem will update or put or delete items Maximum 25 items with total maximum request size 16 MB.
1. Both Query and Scan has size limit of 1 MB Default.
1. 400 ProvisionedThroughoutputExceedException
1. ThoroughOutPut calculations for both read and write.
1. Item size collection should be <10 GB (Don't confuse between item size and item collection size check FAQ).
1. Table size can be unlimited practically.
1. 1 MB maximum limit of data that can be retrieved by a Scan operation
## SQS
1. Messages can contain up to 256 KB.
1. Default Visibility Time Out is 30 seconds maximum is 12 hrs.
1. Long Polling it is 20 seconds.
1. 1 Million requests are free.
1. Can retain up to 14 days.

## SNS
1. Maximum 100,000 topics per account
1. Max 10 Million subscription per topic.
1. Max 256 characters per topic name.
1. You can subscribe until 3 days.

**SNS message structure**
1. MessageId
1. Message
1. Type
1. TopicArn
1. Timestamp
1. Subject
1. Signature
1. SignatureVersion
1. SigningCertURL
1. UnsubscribeURL

**SNS simple API**
1. CreateTopic
1. DeleteTopic
1. ListTopics
1. ListSubscriptionsByTopic
1. SetTopicAttributes
1. GetTopicAttributes
1. AddPermission
1. RemovePermission

## SWF
1. 100 domains per account.
1. Max 1000 open activity tasks.
1. Max 10,000 workflow and activity types.
1. Max workflow can be 1 year measured in seconds.

## S3
1. each object size can be 0 byte to 5 TB.
1. using general put method you can upload only 5 GB.
1. For > 5 GB use multi part uploads.
1. However if object size is > 100 Mb then amazon recommends us to use multi part upload.
1. Check durability and availability values for s3 , s3 infrequent access, RRS ,Glacier
1. Max 100 buckets per user.
1. Bucket names should be 3-63 characters(check the rules)

## EBS
**EBS-Backed storage**
1. Boottime<1min
1. size 16TB

**Instance-Backed storage**
1. Boottime<5min
1. size 10GB

## Cloud Formation
1. Unlimited templates but maximum 60 parameters per template,
1. 200 stacks per account.

## VPC
1. 200 limit on the number of subnets that can be created per VPC