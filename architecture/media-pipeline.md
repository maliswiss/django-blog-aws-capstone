# Media Upload Pipeline — S3 → Lambda → DynamoDB

## The event-driven pattern

Instead of the application polling "have any new files been uploaded?", S3
**pushes** an event to Lambda the instant an object is created. This is
event-driven architecture — reactive, not polling.

```mermaid
sequenceDiagram
    autonumber
    participant D as Django
    participant S3 as S3 Bucket
    participant L as Lambda
    participant DDB as DynamoDB Table

    D->>S3: PutObject (blog-image.jpg)
    Note over S3: Object stored
    S3->>L: Invoke with S3 event payload
    activate L
    L->>L: Parse event['Records'][0]['s3']['object']['key']
    L->>L: Extract filename, timestamp, event name
    L->>DDB: put_item({id, timestamp, Event})
    DDB->>L: 200 OK
    L->>S3: Return "success"
    deactivate L
```

## The Lambda function

```python
import json
import boto3

def lambda_handler(event, context):
    s3 = boto3.client("s3")

    if event:
        filename = str(event['Records'][0]['s3']['object']['key'])
        timestamp = str(event['Records'][0]['eventTime'])
        event_name = str(event['Records'][0]['eventName']).split(':')[0][6:]

        filename2 = filename.split('/')[-1]

        dynamo_db = boto3.resource('dynamodb')
        dynamoTable = dynamo_db.Table('aws-capstone-dynamo')

        dynamoTable.put_item(Item={
            'id': filename2,
            'timestamp': timestamp,
            'Event': event_name,
        })

    return "Lambda success"
```

## The event payload structure

When S3 invokes the Lambda, it passes a JSON event like:

```json
{
  "Records": [
    {
      "eventTime": "2026-01-15T10:30:00.000Z",
      "eventName": "ObjectCreated:Put",
      "s3": {
        "bucket": { "name": "my-blog-media" },
        "object": { "key": "uploads/blog-image.jpg" }
      }
    }
  ]
}
```

The Lambda extracts:
- `key` → the filename
- `eventTime` → when it happened
- `eventName` → what happened (Put, Post, Copy, etc.)

## Why DynamoDB (not RDS) for this?

| Requirement | DynamoDB fit |
|-------------|-------------|
| Simple key-value records | ✅ Perfect |
| High write volume (every upload) | ✅ Scales automatically |
| No complex joins needed | ✅ Don't need SQL |
| Schema may evolve | ✅ Schemaless |
| Fast single-item lookups | ✅ Single-digit ms |

If you needed to query "all uploads in the last week joined with user data",
RDS would be better. For "log every upload as it happens", DynamoDB is ideal —
it's built for high-throughput simple writes.

## Setting up the S3 → Lambda trigger

```
S3 Console → Bucket → Properties → Event notifications → Create
- Event types: All object create events (s3:ObjectCreated:*)
- Destination: Lambda function
- Lambda: select your upload-logger function
```

Or via CloudFormation:
```yaml
S3Bucket:
  Type: AWS::S3::Bucket
  Properties:
    NotificationConfiguration:
      LambdaConfigurations:
        - Event: s3:ObjectCreated:*
          Function: !GetAtt UploadLoggerLambda.Arn
```

## IAM permissions the Lambda needs

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["dynamodb:PutItem"],
      "Resource": "arn:aws:dynamodb:*:*:table/aws-capstone-dynamo"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::my-blog-media/*"
    },
    {
      "Effect": "Allow",
      "Action": ["logs:CreateLogGroup", "logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:*:*:*"
    }
  ]
}
```

## Real-world extensions

This simple logger could grow into:
- **Thumbnail generation** — Lambda resizes uploaded images
- **Virus scanning** — Lambda scans uploads before they go live
- **Content moderation** — Lambda calls Rekognition to detect inappropriate content
- **Notification** — Lambda sends SNS/email when specific files are uploaded

The pattern (S3 event → Lambda → action) is one of the most common serverless
designs on AWS.
