**AWS Exam preparation**
1. Inter region VPC peering is allowed
2. Region / Availability zone / edge location
3. **Compute** -> EC2 (Elastic compute cloud) / EC2 Container service / elastic beanstalk / lambda / lightsail / batch
4. **Storage** -> S3 (Simple storage service) / EFS(Elastic file system) / Glacier / Snowball / Storage Gateway 
5. **RDS** -> mysql / aurora / postgress / sql server / oracle | DynamoDB | Elasticache | Redshift
6. **Migration** -> AWS migration hub / application discovery service / database migration service / server migration service / snowball
7. **Networking and content delivery** -> VPC / Cloudfront / Route53 / API Gateway / Direct connect
8. **Developer tools** -> Codestar / codecommit / codebuild / codedeploy / codepipeline / x-ray / cloud 9
9. **management tools** -> cloudwatch / cloudformation / cloudtrail / config / opsworks / service catalog / systems manager / trusted advisor / managed services 
10. **media services** -> elastic transcoder / mediaconvert / medialive / mediapackage / mediastore / mediatailor
11. **machine learning** -> sagemaker / comprehend / deeplens / lex / machine learning / polly / Rekognition / Amazon translate
12.**Analytics** -> Athena / EMR / cloudsearch / elasticsearch service / kinesis / kinesis video streams / quicksight / data pipeline / glue 
13. **Security&Identity complaince** - IAM / Cognito / Guartduty / Inspector / Macie / Certificate Manager / CloudHSM / Directory Service / WAF / Shield / Artifact
14. **Mobile services** - Mobile hub / Pinpoint / AWS Appsync / Device Farm / Mobile Analytics 
15. **AR & VR** - Sumerian
16. **Application Integration** - Step Function / Amazon MQ / SNS / SQS / SWF
17. **Customer engagement** - connect  / simple email service
18. **Business productivity** - alexa for business / chime / work docs / workmail
19. **internet of things** - IOT / IOT Device management / greengrass 
20 **game development** - gamelift

**Solution Architect** -> AWS Infrastructure / Compute / Storage / Databases / Migration/ Network & content delivery / Management tools / analytics / security & identity complaince / application integration / desktop & app streaming

**IAM **-> Users / Groups / Roles / Policies 
***

**S3** -> Object based storage. 0-5TB. unlimited storage. files stored in buckets. s3 names are universal. read after write consistency of puts of new objects. eventual consistency for overwrite puts / deletes.
S3 Standard / S3 IA / S3 One zone / Glacier(Expedited / standard / bulk)
***
**Elastic Block Store**
Two types of block store device
1. EBS (root volume or data volume) a. persistent b. network attached virtual drives. 
* EBS backed means root or boot volume. At any time EBS volume can be attached to single instance. 
* EBS Volume / EC2 instance must be in same AZ.
* EBS Snapshot -> point in time image/copy  
* per acount 5000 EBS volumes can be created
* per account 10000 snapshots can be created 
* EBS Snapshots are stored in s3 we can access only through EC2 API's. 
* snapshot are region specific
2. Instance Store Ephemeral store / 10GB per device
