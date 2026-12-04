# Car-Calling EC2 configuration

**Status** Proposed. The proposal's planning baseline is one On-Demand Linux `t3.medium` in the public subnet in `us-east-1`. See Sections 7–9 of the final Milestone A proposal.

## Instance and storage

| Setting | Planned configuration |
| --- | --- |
| AMI | Candidate Amazon Linux 2023 x86_64. Select an available Linux AMI in the lab and record its exact ID at launch. |
| Instance type | `t3.medium` (2 vCPUs, 4 GiB RAM), On-Demand. Verify lab availability and capture the selected CPU credit mode. |
| Network | Single public-subnet ENI with a public IPv4 address and the security group in [security-group-rules.md](security-group-rules.md). Record the address again after stop/start. |
| Administrative access | SSH over TCP 22 from one authorized public IPv4 `/32`. Use the approved lab SSH key. |
| AWS identity | Attach the pre-created `LabInstanceProfile` backed by `LabRole`. |
| Persistent data | Dedicated 50 GB `gp3` EBS data volume in the same AZ as the instance. Mount it on the host and bind-mount its MongoDB data directory to `/data/db` in the container. |
| Root volume | Keep the AMI's lab-approved root volume separate. Record the actual root size and account for it in the implementation cost estimate if it adds a charge. |

The proposal fixes the instance size and data-volume size. It leaves the Linux AMI ID, AZ, root-volume size and host mount path for implementation. One usable host mount point is `/srv/car-calling/data`, with MongoDB data in a `mongodb` subdirectory.

## Bootstrap and deploy

1. Install Docker Engine and Docker Compose v2 using a method appropriate to the Linux AMI. Record the versions. Use the Learner Lab instruction-pane terminal for AWS CLI provisioning and inspection.
2. Attach, mount and persist the 50 GB EBS volume. Record its mount identity, and configure the Docker service to wait for the mount or enforce an equivalent startup guard. Use a bind mount with host path autocreation disabled. This prevents a restart from launching MongoDB against the root volume when the data disk is absent.
3. Adapt the existing development Compose setup into three services. Nginx serves the production React/Vite build and proxies same-origin `/api` to the Express service on TCP 5001. Configure MongoDB with a scoped application user on the internal network and `/data/db` backed by EBS. Publish only web listeners on TCP 80 and 443. Add TLS before using 443.
4. Replace the application's Cloudinary image-storage integration with the AWS SDK and the private S3 bucket. Use the instance profile for AWS credentials. Configure production application secrets outside version control and document placeholder names in `.env.example`.
5. Deploy the pinned project revision. Record `docker compose ps`, and use the existing `/api/health` endpoint through Nginx as a health check. Use synthetic accounts for the demo.

## Validate against the proposal

| Check | Evidence to record |
| --- | --- |
| Renter workflow | Browse available vehicles, select a rental period, submit a booking request, and view its status. |
| Vehicle-owner workflow | Create or update a listing, upload its image, review requests, and accept or reject a request. |
| Persistence | Record a known listing or booking, stop/start or restart EC2, confirm the same EBS volume is mounted, and retrieve the same record. |
| Storage and network | Show S3 upload and retrieval via the backend and confirm MongoDB has no public path. |

Record the AMI, Region and AZ, instance and volume IDs, mounted filesystem, Compose versions, deployment commit, and results when verified. The existing website is the application reference for this deployment.

[Car-Calling source](https://github.com/AmrKhaledShawky/Car-Calling) · [EC2 T3 instances](https://aws.amazon.com/ec2/instance-types/t3/) · [Attach an EBS volume](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-attaching-volume.html)
