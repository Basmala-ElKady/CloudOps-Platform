# CC06 — EC2 vs Managed Compute Decision

**Status:** Proposed decision
**Project:** Car-Calling Cloud MVP
**Region:** us-east-1

## 1. Alternatives

| Criterion | Amazon EC2 | AWS Elastic Beanstalk |
|---|---|---|
| Control | Direct control over the Linux host, Docker Compose, security groups and EBS configuration | AWS provisions and manages the environment and deployment resources |
| Operational effort | Higher. The team manages the operating system, Docker, deployment, updates and recovery | Lower for environment provisioning and application deployment. The team still manages application configuration |
| Price | t3.medium Linux On-Demand: $0.0418/hour, approximately $30.51 for 730 hours | No additional Elastic Beanstalk service fee. Underlying EC2 and other resources are billed separately |
| Lab suitability | EC2 is included in the published Learner Lab service baseline used by this project | Elastic Beanstalk availability and required permissions have not been verified in the current Learner Lab |

## 2. Evidence and Sources

- **[Estimated] EC2 cost:** A Linux t3.medium in us-east-1 costs $0.0418/hour. For 730 hours, the estimated compute cost is $30.51/month.
- **[Documented] Elastic Beanstalk pricing:** AWS does not charge an additional Elastic Beanstalk service fee. The underlying AWS resources are billed separately.
- **[Documented] Docker Compose support:** Elastic Beanstalk supports multi-container Docker Compose applications on its current Docker platform.
- **[Documented] Managed resources:** A single-instance Elastic Beanstalk deployment uses EC2 and provisions supporting resources, including a security group, Elastic IP, Auto Scaling group, S3 bucket and CloudFormation stack.
- **[Opinion] Lab suitability:** EC2 is the lower-risk choice for this project because the existing Learner Lab plan is based on direct EC2 usage. Elastic Beanstalk permissions have not been tested.

## 3. Decision and Justification

The project selects one Linux EC2 instance running Docker Compose.

This option provides direct control over the host and the dedicated EBS volume planned for MongoDB persistence. It also supports the planned Nginx, Express and MongoDB services without introducing a managed environment layer.

Elastic Beanstalk supports Docker Compose and reduces some deployment and environment-management work. However, its availability and required permissions in the current Learner Lab are unverified. Its managed resource lifecycle also needs to be evaluated against the project's dedicated database-volume requirements.

## 4. Limitations

The cost figure is a public On-Demand estimate, not an actual Learner Lab charge. It excludes EBS, S3, public IPv4, data transfer, snapshots and other resources.

No deployment benchmark or Elastic Beanstalk permission test has been performed. The decision uses documented service capabilities, public pricing and the project's planned architecture.

## 5. References

1. EC2 T3 specifications and pricing:
   https://aws.amazon.com/ec2/instance-types/t3/
2. Elastic Beanstalk pricing:
   https://aws.amazon.com/elasticbeanstalk/pricing/
3. Elastic Beanstalk Docker Compose QuickStart:
   https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/docker-compose-quickstart.html
4. Elastic Beanstalk Docker platform:
   https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/docker-platform.html
5. Elastic Beanstalk supported platforms:
   https://docs.aws.amazon.com/elasticbeanstalk/latest/platforms/platforms-supported.html

**Evidence classification:** No measurements were performed. Cost values are estimates. Service capabilities are documented facts. The final selection is an engineering judgment based on project requirements and Learner Lab constraints.
