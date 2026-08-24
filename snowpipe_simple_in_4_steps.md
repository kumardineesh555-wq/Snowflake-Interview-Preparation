## Snowpipe
1. You build the Snowpipe in Snowflake using the AUTO_INGEST = TRUE setting.
2. Snowflake automatically creates a hidden, managed SQS queue for that specific pipe.
3. You grab that SQS ARN from the notification_channel column using DESCRIBE PIPE.  
4. You paste that SQS ARN into AWS S3 under the Bucket Properties -> Event Notifications.
