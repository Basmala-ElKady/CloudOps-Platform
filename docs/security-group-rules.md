# Car Calling security group rules

**Status** Proposed for CC05. Apply and test them against the team's EC2 instance in the authorized Learner Lab.

## Inbound rules for car-calling-ec2-sg

| Protocol and port | Source | Purpose and condition |
| --- | --- | --- |
| TCP 443 | Approved demo audience IP or CIDR | Preferred web ingress when TLS is configured with a trusted certificate and a course-approved hostname. |
| TCP 80 | Approved demo audience IP or CIDR | Permit only for an approved synthetic-data HTTP demo or an intentional HTTP-to-HTTPS redirect. If the audience cannot provide fixed IPs, confirm the expected audience and permitted source range with course staff. |
| TCP 22 | Each authorized admin's public IPv4 `/32`, or approved campus/VPN CIDR | SSH fallback if Session Manager is unavailable. Remove the rule if Session Manager is used. |

Security groups are stateful. Responses to allowed connections are automatically permitted. Use one intended web listener by default. Keep Express TCP `5001`, MongoDB TCP `27017`, and Vite TCP `5173` unpublished at the Compose host and absent from security-group ingress. Use the production frontend reverse proxy for browser requests.

## Outbound traffic

Allow outbound HTTPS for the S3 regional API, Session Manager if used, and the approved package and container-image sources. The public subnet's Internet Gateway route supplies the path. The initial lab setup can retain the default outbound rule if the team documents it. Before narrowing it, verify package installation, image pulls, DNS, S3 access and whichever administration path the lab supports. Use an S3 endpoint only if approved and useful for the lab.

## Verify deployed boundaries

| Check | Source and request | Expected result |
| --- | --- | --- |
| Allowed web path | From a permitted client, request `<demo-url>/api/health` through the frontend. | HTTP 200 from Express. |
| Blocked database path | From a client outside EC2, test TCP `27017` against the team's public instance address. | No connection. Confirm MongoDB has no host port binding and the EC2 group has no matching inbound rule. |
| Blocked admin path | From an authorized test client whose IP is outside the SSH allowlist, test TCP `22` on the team's instance. | No connection. With Session Manager, confirm that there is no SSH rule at all. |
| Allowed internal database path | Run a normal seeded listing or booking operation through the frontend. | The API writes the record and retrieves it from MongoDB over the database network. |

For each check, record the date, source, target, command, expected result, actual result and pass/fail. A web-port check by itself covers reachability. The listing or booking test is the functional proof.

[Amazon VPC security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) · [Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) · [Docker Compose networking](https://docs.docker.com/compose/how-tos/networking/)
