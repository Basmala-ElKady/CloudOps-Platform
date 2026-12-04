# Car-Calling security group rules

**Status** Proposed. Apply the security group to the public-subnet EC2 ENI described in Section 7 of the final Milestone A proposal.

## Inbound

| Protocol | Port | Source | Purpose |
| --- | --- | --- | --- |
| TCP | 80 | Intended web audience. Use `0.0.0.0/0` for the public demo if allowed by course staff, or approved CIDRs if required. | Nginx HTTP listener or redirect to HTTPS when TLS is active. |
| TCP | 443 | Intended web audience, using the approved demo source scope. | Nginx HTTPS listener. Configure the hostname and certificate when enabling this service. |
| TCP | 22 | One approved administrator's public IPv4 address as `/32`. | SSH administration. Set the actual address at deployment. |

Express TCP 5001 and MongoDB TCP 27017 are absent from public security-group rules and host port mappings. Nginx reaches Express over Compose networking. Express reaches the database over a Compose network accessible only to the services that need it. The MongoDB bind mount uses the dedicated EBS volume on this EC2 host.

## Outbound

Permit outbound TCP 443 for package downloads, container-image pulls and S3 operations. The S3 prefix-list route uses the Gateway Endpoint when that route is provisioned. HTTPS to approved internet repositories uses the Internet Gateway. If the lab denies endpoint setup, S3 uses the regional public endpoint over HTTPS through the Internet Gateway with LabRole authorization. Security groups are stateful, so response traffic for an allowed flow is permitted automatically. Record the actual egress rules and any dependency that needs a separate rule.

## Verification plan

| Test | Source and path | Expected |
| --- | --- | --- |
| Allowed web | Approved demo client to Nginx, then `/api/health` or a real rental workflow | Reach the application and retrieve a successful response. |
| Blocked MongoDB | External test client to the team's public EC2 address on TCP 27017 | Connection fails. Confirm the port is unpublished and not present in the EC2 ingress rules. |
| Blocked SSH | External test client outside the admin `/32` to the team's EC2 address on TCP 22 | Connection fails. Confirm the authorized admin can use SSH. |
| Blocked direct API | External test client to TCP 5001 | Connection fails while the same-origin Nginx proxy continues to serve `/api`. |
| Allowed storage | Express to the regional S3 endpoint over HTTPS using its instance role | An authorized vehicle-image upload and retrieval succeed. Record Gateway Endpoint association or the approved fallback. |

Run the tests against the team's provisioned workload. Record date, source, destination, expected result, actual result and evidence. Confirm that the EC2 security group does not have any inherited broad SSH rule.

[AWS security groups for EC2 interfaces](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/changing-security-group.html) · [S3 Gateway Endpoint routing](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
