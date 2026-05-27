# Deployment Guide

## Prerequisites

- AWS account + AWS CLI configured
- A VPC with public, private, and data subnets across 2 AZs
- An EC2 KeyPair
- A GitHub Personal Access Token (stored in SSM) for the bootstrap to pull code

## Step 1: Store secrets in SSM Parameter Store

```bash
# Database credentials
aws ssm put-parameter --name "/maliswiss/capstone/username" \
  --value "admin" --type String

aws ssm put-parameter --name "/maliswiss/capstone/password" \
  --value "YOUR_STRONG_PASSWORD" --type SecureString

# GitHub token (for private repo clone during bootstrap)
aws ssm put-parameter --name "/maliswiss/capstone/token" \
  --value "ghp_xxxx" --type SecureString
```

## Step 2: Create the RDS database

Either via console or CloudFormation. Note the endpoint — you'll put it in
`settings.py` (or better, read it from SSM too).

## Step 3: Create the S3 bucket for media

```bash
aws s3 mb s3://your-blog-media-bucket
```

Update `AWS_STORAGE_BUCKET_NAME` in `settings.py`.

## Step 4: Deploy the Lambda upload logger

```bash
# Zip the function
cd src
zip lambda.zip lambda_function.py

# Create the function
aws lambda create-function \
  --function-name blog-upload-logger \
  --runtime python3.11 \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://lambda.zip \
  --role arn:aws:iam::ACCOUNT:role/lambda-dynamodb-role
```

## Step 5: Create the DynamoDB table

```bash
aws dynamodb create-table \
  --table-name aws-capstone-dynamo \
  --attribute-definitions AttributeName=id,AttributeType=S \
  --key-schema AttributeName=id,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
```

## Step 6: Wire S3 → Lambda trigger

```bash
aws s3api put-bucket-notification-configuration \
  --bucket your-blog-media-bucket \
  --notification-configuration '{
    "LambdaFunctionConfigurations": [{
      "LambdaFunctionArn": "arn:aws:lambda:region:ACCOUNT:function:blog-upload-logger",
      "Events": ["s3:ObjectCreated:*"]
    }]
  }'
```

## Step 7: Launch the web tier

The `cloudformation/userdata.sh` bootstraps each EC2 instance:
1. Installs Python, pip, git, MySQL dev libraries
2. Pulls a GitHub token from SSM
3. Clones this repo
4. Installs requirements
5. Runs migrations
6. Starts the Django server

Deploy via an Auto Scaling Group + Launch Template that uses this UserData.

## Step 8: Verify

- Open the ALB DNS name → should see the blog
- Register a user, create a post with an image
- Check the S3 bucket → image should be there
- Check DynamoDB → a metadata record should appear
- Check the image loads via CloudFront

## Local development

For local work without the full AWS stack:

```bash
cd src
pip install -r requirements.txt

# Use SQLite locally (edit settings.py DATABASES)
export SECRET_KEY="dev-key"
python manage.py migrate
python manage.py runserver
```

## Troubleshooting

### `mysqlclient` won't install
```bash
# On Ubuntu/Debian
sudo apt-get install python3-dev default-libmysqlclient-dev build-essential
```

### Django can't reach RDS
- Check the DB security group allows 3306 from the web tier SG
- Verify the RDS endpoint in settings.py
- Test: `mysql -h ENDPOINT -u admin -p` from a web instance

### Media uploads fail
- Check the EC2 instance role has `s3:PutObject` on the bucket
- Verify `AWS_STORAGE_BUCKET_NAME` is correct
- Check `django-storages` and `boto3` are installed

### Lambda not firing
- Check the S3 event notification is configured
- Check the Lambda has permission to be invoked by S3
- Look at CloudWatch Logs for the Lambda

## Clean up

```bash
# Empty + delete S3
aws s3 rm s3://your-blog-media-bucket --recursive
aws s3 rb s3://your-blog-media-bucket

# Delete DynamoDB
aws dynamodb delete-table --table-name aws-capstone-dynamo

# Delete Lambda
aws lambda delete-function --function-name blog-upload-logger

# Delete the CloudFormation stacks (web tier, RDS)
aws cloudformation delete-stack --stack-name blog-capstone

# Remove SSM parameters
aws ssm delete-parameter --name "/maliswiss/capstone/username"
aws ssm delete-parameter --name "/maliswiss/capstone/password"
aws ssm delete-parameter --name "/maliswiss/capstone/token"
```
