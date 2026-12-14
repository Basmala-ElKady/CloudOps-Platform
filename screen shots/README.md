# AWS Academy Learner Lab evidence

The Car Calling stack ran in the AWS Academy Learner Lab in `us-east-1`. The deployment uses Docker Compose on EC2 for the gateway, API and MongoDB. AWS Systems Manager runs the deployment commands, an encrypted EBS volume holds MongoDB data, and a private, versioned S3 bucket holds listing images.

| Screenshot | What it shows |
| --- | --- |
| [01 – Lab budget](01-lab-budget.jpg) | The Learner Lab budget display before deployment verification. |
| [02 – Stack and EC2](02-stack-and-ec2.jpg) | The completed CloudFormation stack, the running EC2 instance and its Systems Manager status. |
| [03 – Systems Manager rollout](03-ssm-rollout.jpg) | Systems Manager accepted the application rollout command. |
| [04 – CloudFormation resources](04-cloudformation-resources.jpg) | CloudFormation reported the expected resources and their creation status. |
| [05 – Buildx diagnosis](05-buildx-diagnosis.jpg) | The first Compose build failed because the host's Buildx version was below the requirement. The bootstrap now installs a pinned, checksum-verified Buildx release. |
| [06 – EBS, VPC and S3](06-ebs-vpc-s3.jpg) | EBS encryption, private subnet routing, S3 versioning and S3 Block Public Access. |
| [07 – Production Compose health](07-production-compose-health.jpg) | The gateway, API and MongoDB were healthy after the corrected build. The production API returned HTTP 200. |
| [08 – S3 version recovery](08-s3-version-recovery.jpg) | A disposable object was overwritten, recovered from its prior version and deleted. An unsigned direct request was denied. |

The live application also served a listing image uploaded by an owner through the private S3 bucket. A renter booked the car and the owner confirmed the booking.
