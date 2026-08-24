# How to configure Snowpipe
### Step 1: Create a Target Table in Snowflake
Snowpipe requires a destination table where the automated S3 data will be loaded. Log into Snowflake and create your table.  

```sql
CREATE OR REPLACE TABLE my_target_table (
    id INT,
    name STRING,
    created_at TIMESTAMP
);
```

### Step 2: Create a File Format Object
A file format tells Snowpipe how to parse the incoming files (e.g., CSV, JSON, Parquet) from your S3 bucket.
```sql
CREATE OR REPLACE FILE FORMAT my_csv_format
  TYPE = 'CSV'
  FIELD_DELIMITER = ','
  SKIP_HEADER = 1
  NULL_IF = ('NULL', 'null')
  EMPTY_FIELD_AS_NULL = TRUE;
```  
### Step 3: Create the Snowpipe  
  Create the pipe object. The core of a Snowpipe is a COPY INTO statement that moves data from your existing S3 stage (created in the previous guide) into your target table.  
```sql
CREATE OR REPLACE PIPE my_snowpipe
  AUTO_INGEST = TRUE
  AS
  COPY INTO my_target_table
  FROM @my_s3_stage
  FILE_FORMAT = (FORMAT_NAME = 'my_csv_format');
```
Note: `AUTO_INGEST = TRUE` tells Snowflake to listen for event notifications from AWS.
### Step 4: Retrieve the SQS Queue ARN  
  Snowflake automatically creates an AWS SQS (Simple Queue Service) queue dedicated to your pipe. You must find its ARN to link it to S3.
1. Run the describe command in Snowflake
   ```sql  
   DESCRIBE PIPE my_snowpipe;
   ```
2. Locate the notification_channel column in the output grid.
3. Copy the ARN string value. It will look like this: `arn:aws:sqs:us-east-1:123456789012:sf-snowpipe-ABC123XYZ...`
### Step 5: Configure Event Notifications in AWS S3
  Now, configure your S3 bucket to broadcast an event notification to Snowflake's SQS queue every time a new file is uploaded.
1. Open the AWS S3 Console and click on your bucket name.  
2. Go to the Properties tab.  
3. Scroll down to the Event notifications section and click Create event notification.  
4. Configure the settings  
     * Event name: `SnowpipeEvent`  
     * Prefix / Suffix (Optional): Define a specific folder (e.g., `incoming/`) or extension (e.g., `.csv`) if you don't want to process the entire bucket.  
     * Event types: Check the box for All object creation events (`s3:ObjectCreated:*`)  
5. Scroll down to the Destination section:
     + Select SQS queue.  
     * Choose Specify SQS queue ARN.  
     * Paste the `notification_channel` ARN you copied from Snowflake in Step 4   
6. Click Save changes
### Step 6: Test the Automated Pipeline
  Your automated pipeline is now live! Test it by dropping a file into S3.
1. Upload a valid CSV file to your S3 bucket.
2. Wait roughly 10 to 60 seconds for AWS to trigger the notification and Snowpipe to process it.
3. Check the Snowpipe status in Snowflake to verify it is running successfully:
   ```sql
   SELECT SYSTEM$PIPE_STATUS('my_snowpipe');
   ``` 
