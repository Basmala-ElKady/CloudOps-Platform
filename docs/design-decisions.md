# Car-Calling design decisions

**Status** Proposed. These records align with Sections 4, 5 and 7–9 of the final Milestone A proposal. Measurements and AWS checks remain pending.

## DD-01 · Single EC2 instance in the public subnet

| Item | Decision record |
| --- | --- |
| Question | How should the team host the existing app for the course demo? |
| Alternatives | One public-subnet EC2 host running Docker Compose, or separate managed compute and database services. |
| Criteria | Learner Lab availability, operational effort, cost and the scope of the renter and owner flows. |
| Choice | One Linux `t3.medium` in `us-east-1`. Reserve one private subnet without a direct Internet Gateway route. Keep load balancing, auto scaling, multi-instance high availability and a managed database outside the initial MVP. |
| Evidence and limits | The published Learner Lab baseline cited in the proposal includes the selected instance size. Verify current availability. Measure CPU and memory during the two workflows and record limits of running the whole stack on one instance. |

[EC2 T3 instance reference](https://aws.amazon.com/ec2/instance-types/t3/)

## DD-02 · EBS for MongoDB and private S3 for vehicle images

| Item | Decision record |
| --- | --- |
| Question | Where should database records and images persist? |
| Alternatives | Keep all persistent data on the EC2 host, or split MongoDB files onto EBS and vehicle images into S3. |
| Criteria | Filesystem needs, separate data lifecycles, access control and recovery. |
| Choice | Attach a separate 50 GB `gp3` data volume and bind MongoDB's directory to `/data/db`. Replace Cloudinary with the AWS SDK and a private S3 bucket. Keep Block Public Access enabled and enable versioning if the lab allows it. |
| Evidence and limits | Verify that a known record survives EC2 stop/start or restart. Verify a real app image upload and retrieval. Demonstrate version history where permitted and record any lab restriction. |

[EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html) · [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)

## DD-03 · Nginx and three Docker Compose services

| Item | Decision record |
| --- | --- |
| Question | How should the existing development stack become deployable? |
| Alternatives | Continue serving Vite in development mode, or serve the production React build through Nginx with Express and MongoDB as separate services. |
| Criteria | Repeatability, service separation, port exposure and resource usage. |
| Choice | Serve the production build with Nginx and proxy `/api` to Express. Publish web ports 80 and 443 only, with 443 used once TLS is configured. Keep 5001 and 27017 internal. |
| Evidence and limits | The repository already contains the three components and a development Compose stack. Record a measured build or runtime comparison during CC09. Verify the production stack supports the full renter and owner workflows. |

[Car-Calling repository](https://github.com/AmrKhaledShawky/Car-Calling) · [Docker Compose networking](https://docs.docker.com/compose/how-tos/networking/)

## DD-04 · Prefer the S3 Gateway Endpoint when available

| Item | Decision record |
| --- | --- |
| Question | How should the EC2 backend reach S3? |
| Alternatives | Use the regional S3 service through a Gateway Endpoint, or use the regional public endpoint through the Internet Gateway. |
| Criteria | Learner Lab permissions, intended route, cost and S3 authorization. |
| Choice | Associate the S3 Gateway Endpoint with the public subnet's route table. Use the Internet Gateway HTTPS path if the lab denies endpoint setup. Keep the bucket private and use LabRole on either path. |
| Evidence and limits | AWS documents the S3 prefix-list route and no additional hourly endpoint charge. The proposal's published lab baseline does not confirm endpoint creation permissions. Capture the actual route, or the lab error and fallback evidence. |

[AWS S3 Gateway Endpoint routing](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)

## MVP boundary and success criteria

Renters browse available vehicles, choose a rental period, submit a booking request and view its status. Vehicle owners create or update a listing, upload photos, review booking requests and accept or reject a request. Administrator access remains in scope. Delivery is outside the cloud MVP. Deployment acceptance also requires MongoDB persistence after EC2 stop/start or restart, authorized private S3 upload and retrieval through the backend role, and no public MongoDB access.

## Milestone A cost baseline

These are the proposal's public On-Demand reference assumptions for `us-east-1`, in USD. They are planning estimates.

| Component | Assumption | Monthly estimate |
| --- | --- | ---: |
| EC2 | One Linux `t3.medium` × 730 h × $0.0418/h | $30.51 |
| EBS data volume | 50 GB `gp3` × $0.08/GB-month | $4.00 |
| S3 Standard | 5 GB × $0.023/GB-month | $0.12 |
| Public IPv4 | One in-use address × 730 h × $0.005/h | $3.65 |
| S3 Gateway Endpoint | No additional hourly endpoint charge | $0.00 |
| **Proposal total** | | **$38.28** |

The proposal excludes data transfer, S3 requests, snapshots, monitoring, taxes and possible T3 Unlimited surplus CPU-credit charges. Include any additional root-volume costs and actual resource usage in the implementation estimate. The published student-guide baseline cited by the proposal is a $50 lab budget. Stop EC2 between work sessions and monitor lab credit and retained storage.

[EC2 T3 reference](https://aws.amazon.com/ec2/instance-types/t3/) · [EBS pricing](https://aws.amazon.com/ebs/pricing/) · [S3 pricing](https://aws.amazon.com/s3/pricing/) · [VPC and public IPv4 pricing](https://aws.amazon.com/vpc/pricing/)
