# Car Calling VPC design

**Status** Proposed for CC05. Record actual resource IDs and route associations under the provisioning issue (CC11).

## Network layout

| Resource | Proposed value | Purpose |
| --- | --- | --- |
| AWS Region | `us-east-1` | Course-approved primary Region. Use `us-west-2` if the lab requires it, and update the design and evidence together. |
| Availability Zone | `us-east-1a`, subject to lab availability | Place both subnet definitions in the selected AZ for this single-instance design. The EC2 instance and its EBS data volume must be in the same AZ. |
| VPC | `car-calling-vpc` · `10.20.0.0/16` | IPv4 only. Enable DNS resolution and DNS hostnames. |
| Public subnet | `car-calling-public` · `10.20.1.0/24` | Hosts the EC2 instance. Explicitly assign the instance a public IPv4 address for the demo. |
| Private subnet | `car-calling-private` · `10.20.2.0/24` | Reserved for future internal resources. Disable automatic public IPv4 assignment. |
| Internet Gateway | `car-calling-igw` | Attach it to the VPC and use it as the public route table's default route. |

Check the CIDRs against any network the team plans to connect to. Associate each subnet explicitly with its route table.

| Route table | Association | Destination | Target |
| --- | --- | --- | --- |
| `car-calling-public-rt` | Public subnet | `10.20.0.0/16` | `local` |
| `car-calling-public-rt` | Public subnet | `0.0.0.0/0` | Internet Gateway |
| `car-calling-private-rt` | Private subnet | `10.20.0.0/16` | `local` |

## Data paths

1. A demo user reaches the EC2 public IPv4 address or course-approved hostname through the Internet Gateway. The EC2 security group permits the selected web listener from the approved audience.
2. The frontend serves React and proxies `/api` to `backend:5001` over a Compose network. Express reaches `mongodb:27017` over a separate database network. The frontend belongs only to the web network. MongoDB belongs only to the database network.
3. MongoDB writes to `/data/db`, backed by a dedicated EBS volume attached to the public-subnet EC2 instance. EBS is block storage attached to the host.
4. Express makes outbound HTTPS calls to the regional S3 endpoint via the host's internet route. The bucket stays private with Block Public Access enabled. IAM governs the request independently of the network route.

See [architecture-diagram.png](architecture-diagram.png), [security-group-rules.md](security-group-rules.md), and [iam-design.md](iam-design.md).

## Provisioning evidence

Record the selected Region and AZ, VPC and subnet IDs, both route-table IDs and their associations, the Internet Gateway attachment, the instance ID, and the security group ID. Save sanitized AWS Console screenshots or CLI output. The private route table should show only the VPC-local route. Record any Learner Lab error and the instructor-approved alternative for a blocked required resource.

[Amazon VPC route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) · [Internet Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)
