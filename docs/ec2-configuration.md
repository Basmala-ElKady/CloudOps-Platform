# Car Calling EC2 configuration

**Status** Proposed for CC05. Validate lab availability and costs before provisioning.

## Instance settings

| Setting | Proposed value |
| --- | --- |
| Name and placement | `car-calling-app` in `car-calling-public`, primary Region `us-east-1`, candidate AZ `us-east-1a` |
| AMI | Official Amazon Linux 2023, x86_64. Record the AMI ID in the selected Region when launching. |
| Instance type | `t3.medium` (2 vCPUs, 2 GiB RAM), subject to lab availability and pricing. Use standard CPU credits if permitted and measure headroom during build and demo. |
| Public IPv4 | Assign at launch for the demo. Record the current address after each stop/start. Review the IPv4 charge in the project cost estimate. |
| Root storage | Proposed encrypted 16 GiB `gp3` for the OS, images and logs |
| Data storage | Proposed encrypted 8 GiB `gp3` in the same AZ. Mount at `/srv/car-calling/data` and bind `/srv/car-calling/data/mongodb` into the database at `/data/db`. |
| Instance profile | Course-provided `LabInstanceProfile` backed by `LabRole`, where available |
| Metadata service | Require IMDSv2. Test role retrieval inside the backend container. A response hop limit of 2 may be needed for bridge networking. See [iam-design.md](iam-design.md). |
| Administration | Use AWS Systems Manager Session Manager if the lab supports it. Otherwise allow SSH with the lab key and authorized source CIDRs in [security-group-rules.md](security-group-rules.md). |

## Bootstrap and run

1. Install Docker Engine and the Compose v2 plugin using approved sources. Start Docker and record `docker version` and `docker compose version`. Limit access to the Docker daemon to authorized host admins.
2. Fetch the approved project revision. The reviewed Car Calling baseline is [20e5bd3](https://github.com/AmrKhaledShawky/Car-Calling/tree/20e5bd3a9d0781156fe83d6eccfbd80e551d6423). Record the actual cloud deployment revision.
3. Attach the data disk, verify its device identity and filesystem, and mount using its filesystem UUID. Format only a verified new, blank volume. Create the MongoDB data directory on the mounted volume. Ensure the EBS mount is available before Docker can start or automatically restart the stack. Use a mount dependency and a preflight such as `mountpoint -q /srv/car-calling/data`. Disable automatic creation of the bind source directory so a missing mount cannot silently write database files to the root disk.
4. Use a production frontend build and same-origin `/api`. Set `NODE_ENV=production`, the deployed frontend URL, `MONGODB_URI` with the `mongodb` service hostname, and unique `JWT_SECRET` and `JWT_REFRESH_SECRET` values in protected runtime configuration. Use a MongoDB application user scoped to the application database. Keep a secret-free `.env.example` in Git.
5. Deploy with `docker compose up -d --build`. Verify `docker compose ps` and the existing `/api/health` endpoint through the public frontend proxy. Test the owner and renter flows using synthetic accounts. Check `docker stats --no-stream` and disk usage during build and demo. If memory pressure blocks an on-host build, use approved prebuilt images or get approval for a larger instance.

## Evidence to record

Record the AMI ID, instance type and ID, Region/AZ, public endpoint, deployed commit, Docker and Compose versions, volume ID and mount, and health check output. Keep resource IDs and measurements distinct from proposed settings. Omit passwords, private keys and authorization headers from evidence.

[Amazon Linux 2023 on EC2](https://docs.aws.amazon.com/linux/al2023/ug/ec2.html) · [EC2 instance metadata options](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-options.html) · [EBS volume requirements](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-attaching-volume.html)
