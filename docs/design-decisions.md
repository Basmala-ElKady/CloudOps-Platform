# Car Calling design decisions

**Status** Proposed for CC05. These records capture the initial comparisons for CC06, CC07 and CC10. Update the evidence and decisions after the team runs its experiments.

## DD-01 · Run Compose on one public-subnet EC2 instance

| Item | Decision record |
| --- | --- |
| Question | Where should the team host the three Car Calling services for the course demo? |
| Alternatives | One EC2 instance runs the full stack. ECS on Fargate moves container scheduling to AWS and can use a separately hosted database. |
| Criteria | Learner Lab support, course EC2/VPC requirements, operating effort, network exposure, price and recovery. |
| Choice | Use one Linux EC2 instance in the public subnet. The site has a direct demo path and the team can demonstrate actual EC2, Docker, EBS and VPC operations with a small resource set. Put the database behind Compose networking and reserve the private subnet for future internal services. |
| Evidence | **Documented** The course requires an EC2 deployment and describes the single-instance public-subnet pattern. **Estimate** One small instance should suit the synthetic workload, subject to image build and demo measurements. |
| Limits | An instance outage stops the stack. A larger workload or availability requirement calls for a new comparison with managed compute and a separate datastore. Compare EC2 and public IPv4 charges using the selected Region and actual runtime. |

[Amazon EC2 pricing](https://aws.amazon.com/ec2/pricing/on-demand/) · [AWS Fargate pricing](https://aws.amazon.com/fargate/pricing/)

## DD-02 · Use EBS for MongoDB and S3 for listing photos

| Item | Decision record |
| --- | --- |
| Question | Where should listing records, bookings and their photos persist? |
| Alternatives | Store records and image files together on EC2-attached EBS. Store MongoDB files on EBS and listing photos as S3 objects. |
| Criteria | Database filesystem access, crash recovery, image version history, controlled sharing, and storage and request charges. |
| Choice | Attach a separate EBS data disk for MongoDB. Store synthetic photos in versioned S3 with Block Public Access and keep object keys in MongoDB. Restore a snapshot to a separate volume and verify a sample record. |
| Evidence | **Documented** EBS supplies attachable block storage and S3 supports versioned objects and presigned URLs. **Estimate** S3 request and version storage charges depend on the demo traffic, image sizes and retained versions. |
| Limits | An EBS snapshot does not capture S3 objects. Verify restoration and S3 version retrieval independently. A course restriction on S3 or snapshot restores requires recorded evidence and the course-approved alternative. |

[EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html) · [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)

## DD-03 · Separate frontend, API and database in Compose

| Item | Decision record |
| --- | --- |
| Question | How should the Car Calling application components be packaged? |
| Alternatives | One web container serves compiled React and the API, with MongoDB as a second service. Three containers separate the production frontend/proxy, Express and MongoDB. |
| Criteria | Docker reuse, routing, image size, update independence, startup complexity and database exposure. |
| Choice | Use three services. Reuse the existing frontend/backend split, publish the proxy only, and give only Express access to MongoDB over the database network. Serve the browser UI and `/api` at the same origin. |
| Evidence | **Observed in source** The project already has separate frontend and backend Dockerfiles and a three-service development Compose file. **Measurement pending** In CC09, compare the current and production frontend image sizes using `docker image inspect --format '{{.Size}}'` on the same architecture and source revision. Record both byte counts, build conditions and application health after the change. Use the result in CC10. |
| Limits | Three services require additional networking and health configuration. If separate images add unacceptable operational or resource overhead, revisit the two-service option. |

[Car Calling baseline](https://github.com/AmrKhaledShawky/Car-Calling/tree/20e5bd3a9d0781156fe83d6eccfbd80e551d6423) · [Docker Compose networking](https://docs.docker.com/compose/how-tos/networking/) · [Docker multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
