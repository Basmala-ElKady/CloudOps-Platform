# Car-Calling VPC design

**Status** Proposed. This document implements the network design in Section 7, Figure 1, and the Learner Lab decisions in Section 9 of the final Milestone A proposal. The team has yet to provision or verify resources.

## Placement and addressing

| Component | Planned configuration |
| --- | --- |
| AWS Region | `us-east-1` |
| VPC | One IPv4 VPC. Suggested CIDR `10.20.0.0/16`. |
| Public subnet | Suggested CIDR `10.20.1.0/24`. Hosts the single Linux EC2 instance. Give its ENI a public IPv4 address for web access and restricted SSH. |
| Private subnet | Suggested CIDR `10.20.2.0/24`. Reserved for future private resources. Disable automatic public IPv4 assignment. |
| Availability Zone | Select a permitted AZ in `us-east-1` at launch. Place EC2 and its dedicated EBS volume in the same AZ. |
| Internet Gateway | Attach to the VPC. The public route table uses it for general internet traffic. |
| S3 Gateway Endpoint | Plan the regional service `com.amazonaws.us-east-1.s3`. Associate it with the public route table used by EC2. |

The proposal leaves the CIDRs and exact AZ open. The CIDRs above are implementation values and should be checked against the team's lab network before launch.

## Route tables

| Association | Destination | Target |
| --- | --- | --- |
| Public subnet | `10.20.0.0/16` | `local` |
| Public subnet | `0.0.0.0/0` | Internet Gateway |
| Public subnet | AWS-managed S3 prefix list for `us-east-1` | S3 Gateway Endpoint. AWS adds the route when the table is associated. |
| Private subnet | `10.20.0.0/16` | `local` |

The more specific S3 prefix-list route carries traffic to supported regional S3 destinations when the endpoint is in place. The private route table has no direct Internet Gateway route. This MVP uses no NAT Gateway. If endpoint creation or route-table association is denied, record the lab result and use the proposal's fallback. Express accesses the regional S3 endpoint over HTTPS through the Internet Gateway using LabRole, with the bucket kept private and Block Public Access enabled.

## Expected traffic

1. Renters and vehicle owners reach the public EC2 web listener on TCP 80 or 443 through the Internet Gateway and the EC2 ENI security group.
2. Nginx serves the production React build and forwards `/api` to Express on internal TCP 5001. Express reaches MongoDB on internal TCP 27017 using Compose DNS. MongoDB runs on the same EC2 host and writes its files to the dedicated EBS data volume.
3. Express uses the AWS SDK and EC2 instance profile to send authenticated HTTPS requests to the private S3 bucket. The planned path uses the Gateway Endpoint.
4. The authorized administrator reaches SSH on TCP 22 only from the approved public IPv4 address as a `/32`.

Record the deployed VPC, subnets, route tables and associations, Internet Gateway ID, optional endpoint ID or fallback evidence, and the EC2 security group ID. Use [architecture-diagram.png](architecture-diagram.png) as the design reference and [security-group-rules.md](security-group-rules.md) for planned verification.

[Milestone A architecture reference · AWS S3 Gateway Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) · [VPC route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
