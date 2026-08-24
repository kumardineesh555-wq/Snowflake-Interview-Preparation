# Storage Integration  

### Step 1: Create an IAM Policy in AWS
1. Open the AWS IAM Console.
2. From the left pane, click Policies, then click Create policy.
3. Switch to the JSON tab and paste the following policy (replace your-s3-bucket-name with your actual bucket name.
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:GetObjectVersion"
            ],
            "Resource": "arn:aws:s3:::your-s3-bucket-name/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket",
                "s3:GetBucketLocation"
            ],
            "Resource": "arn:aws:s3:::your-s3-bucket-name"
        }
    ]
}

```
4. Click Next, name the policy (e.g., snowflake_s3_policy), and click Create policy

### Step 2: Create the IAM Role in AWS
1. In the IAM Console, select Roles from the left pane and click Create role.
2. For the trusted entity type, select AWS account.  
3. Check the box for Require external ID. For now, type a placeholder ID like 0000 (you will update this later).  
4. Click Next. Search for and select the snowflake_s3_policy you created in Step 1.  
5. Click Next, name the role (e.g., snowflake_s3_role), and click Create role.
6. Open your newly created role and copy the Role ARN (e.g., arn:aws:iam::123456789012:role/snowflake_s3_role).

### Step 3: Create the Storage Integration in Snowflake  
  Now, log into Snowflake and create the integration object using your ACCOUNTADMIN role.

```
-- Switch to the ACCOUNTADMIN role
USE ROLE ACCOUNTADMIN;

-- Create the storage integration
CREATE OR REPLACE STORAGE INTEGRATION s3_storage_int
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = 'S3'
  ENABLED = TRUE
  STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::123456789012:role/snowflake_s3_role' -- Replace with your Role ARN
  STORAGE_ALLOWED_LOCATIONS = ('s3://your-s3-bucket-name/'); -- Replace with your bucket path

```
### Step 4: Retrieve Snowflake IAM User Details  
  Once created, Snowflake automatically spawns an internal IAM user for your account. You need to extract its details to complete the handshake.  
1. Run the following command in your Snowflake worksheet:
    ```DESCRIBE INTEGRATION s3_storage_int;```
2.Look at the output grid and record the values for these two properties:
   STORAGE_AWS_IAM_USER_ARN: The internal AWS user created for your Snowflake account (e.g., arn:aws:iam::987654321098:user/abc1-l-prod-user)
   STORAGE_AWS_EXTERNAL_ID: A unique ID required to authorize the trust relationship (e.g., MYACCOUNT_SFCRUNTIME4_...).

### Step 5: Update the IAM Role Trust Relationship in AWS  
Go back to AWS to link your Snowflake credentials to your IAM role, finalizing the security loop. 
1. Navigate back to your snowflake_s3_role in the AWS IAM Console.  
2. Select the Trust relationships tab and click Edit trust policy. 
3. Replace the policy with the following structure, populating the values you grabbed from Step 4.

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "STORAGE_AWS_IAM_USER_ARN_FROM_STEP_4"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "STORAGE_AWS_EXTERNAL_ID_FROM_STEP_4"
        }
      }
    }
  ]
}
```  
4. Click Update policy.

### Step 6: Create an External Stage in Snowflake  
```
-- Create an external stage referencing the integration
CREATE OR REPLACE STAGE my_s3_stage
  URL = 's3://your-s3-bucket-name/'
  STORAGE_INTEGRATION = s3_storage_int;

-- Test the connection by listing files in the bucket
LIST @my_s3_stage;

```
