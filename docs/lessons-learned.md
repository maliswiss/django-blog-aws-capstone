# Lessons Learned

## What worked well

### Reading secrets from SSM Parameter Store
DB credentials and the GitHub token live in SSM, not in code. The app reads
them at runtime with `boto3 ssm.get_parameter(WithDecryption=True)`. Nothing
sensitive ever touches the repo.

### `django-storages` for S3 media
With `DEFAULT_FILE_STORAGE = 'storages.backends.s3boto3.S3Boto3Storage'`,
Django transparently stores all uploaded media in S3. Application code doesn't
change — `model.image.url` just returns an S3/CloudFront URL.

### Event-driven upload logging
S3 → Lambda → DynamoDB means uploads are logged the instant they happen, with
zero polling and zero application-side code. The decoupling is elegant.

### `python-decouple` for SECRET_KEY
`SECRET_KEY = config('SECRET_KEY')` reads from environment. No secret in source,
no accidental commit of the Django secret key.

---

## What didn't work the first time

### Secrets hardcoded in settings.py
The starting code had the DB password and RDS endpoint right in `settings.py`.

**Fix:** Moved credentials to SSM Parameter Store (SecureString), read via
boto3. Moved `SECRET_KEY` to environment via `python-decouple`.

### Media disappeared after instance termination
First version stored uploads on the EC2 local disk. When the Auto Scaling Group
replaced an instance, all uploaded media vanished.

**Fix:** `django-storages` + S3. Media now lives in durable object storage,
independent of instance lifecycle.

### `mysqlclient` build failure on EC2
`pip install mysqlclient` failed with a compiler error during bootstrap.

**Fix:** Install system dependencies first:
```bash
apt-get install python3-dev default-libmysqlclient-dev build-essential
```

### Media slow for users far from the bucket region
Serving media straight from S3 (single region) was slow for distant users.

**Fix:** CloudFront in front of the S3 bucket — global edge caching.

### Lambda didn't fire on upload
Configured the Lambda but uploads weren't logged. The S3 event notification
wasn't set up, and the Lambda lacked invoke permission from S3.

**Fix:** Added the S3 event notification + `lambda:InvokeFunction` permission
for the S3 service principal.

---

## What I'd do differently

### Read the RDS endpoint from SSM too
The RDS endpoint is still in `settings.py` as a placeholder. Better: store it
in SSM at deploy time and read it like the credentials. Then the same code
works across dev/staging/prod with no edits.

### Containerize with ECS/Fargate
Instead of EC2 + UserData bootstrap, package Django in a Docker image and run
on ECS Fargate. No servers to manage, faster deploys, better resource use.

### Use RDS Proxy
For a high-traffic blog, RDS Proxy pools database connections, preventing the
"too many connections" problem when many Django workers each open connections.

### CI/CD pipeline
A GitHub Actions workflow could: run tests → build → push image → update ECS
service. Right now deployment is manual bootstrap.

### CloudFront for the app too (not just media)
Currently CloudFront only fronts the media bucket. It could also front the ALB
for the dynamic content, adding edge caching for static pages and global TLS
termination.

### Separate static and media buckets
`collectstatic` output (CSS/JS) and user uploads (media) have different access
patterns and lifecycle. Two buckets would be cleaner than one.

---

## Surprises

### Django + S3 "just works"
I expected media-in-S3 to require lots of code changes. With `django-storages`,
it's three settings lines. Django's storage abstraction is well designed.

### SSM Parameter Store is free (mostly)
Standard parameters are free up to 10,000. SecureString uses KMS (tiny cost).
For storing a handful of secrets, it's essentially free — no reason to hardcode.

### The capstone touches 9 AWS services
ALB, ASG, EC2, RDS, S3, CloudFront, Lambda, DynamoDB, SSM, VPC... building this
showed how real applications stitch many managed services together, each doing
one job well.

### `collectstatic` to S3 is slow the first time
Uploading hundreds of static files to S3 on first `collectstatic` takes a
while. Subsequent runs only upload changes.

---

## Skills practiced

- [x] Django application deployment
- [x] django-storages + S3 for media
- [x] SSM Parameter Store for secrets
- [x] python-decouple for environment config
- [x] RDS MySQL integration
- [x] Application Load Balancer + Auto Scaling Group
- [x] S3 event notifications
- [x] Lambda function (Python)
- [x] DynamoDB put_item
- [x] Event-driven architecture (S3 → Lambda → DynamoDB)
- [x] CloudFront CDN for media
- [x] VPC design (public/private/data subnets)
- [x] IAM roles for EC2 and Lambda
- [x] EC2 UserData bootstrapping
- [x] Multi-service AWS architecture
