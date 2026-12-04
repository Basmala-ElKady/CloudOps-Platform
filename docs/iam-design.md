# Car-Calling IAM and S3 access

**Status** Proposed. This design uses the pre-created `LabInstanceProfile` and `LabRole` required by the final Milestone A proposal. Effective permissions, S3 versioning and Gateway Endpoint operations must be verified in the current Learner Lab session.

## Permission matrix

| Identity or actor | Required operations | Scope and credential source |
| --- | --- | --- |
| Team members provisioning AWS | Plan and inspect the VPC, subnets, route tables, Internet Gateway, endpoint and security group. Launch EC2, attach the provided profile, and attach or inspect EBS. | Use the lab console or temporary credentials supplied by the Learner Lab terminal. Use sanctioned operations in `us-east-1`. |
| Storage operators | Create or configure the S3 bucket, keep Block Public Access enabled, verify versioning if permitted, and manage EBS snapshots and cleanup. | Use the lab operator session. The available permissions govern which operations can be carried out. |
| Express backend on EC2 | `s3:PutObject` and `s3:GetObject` for vehicle images. | Use AWS SDK temporary credentials from `LabInstanceProfile` / `LabRole`. The desired object scope is the project bucket and its vehicle-image prefix, for example `arn:aws:s3:::BUCKET/vehicle-images/*`. Label this as intended scope until the lab's effective permissions are confirmed. |
| Renter, vehicle owner, or administrator | Use Car-Calling app permissions for vehicle image access and approved uploads. | The backend authorizes the request and accesses S3 with its role. App users receive no AWS credentials. |

The app should retain each image's S3 object key in MongoDB. Verify that a listing remains usable after upload and refresh. Keep the bucket private, retain all Block Public Access settings, and enable versioning when the available lab permissions allow it. Use the S3 Gateway Endpoint on the EC2 subnet's public route table when available. If endpoint setup is denied, use authenticated HTTPS to the regional S3 public endpoint through the Internet Gateway. The network path does not grant S3 authorization.

## Learner Lab boundaries

Use the provided profile as-is. The design depends on no IAM user, group or custom role creation. Record effective access separately from desired least privilege. Keep temporary lab credentials, app secrets and signed URLs out of Git and evidence. Use a pinned and reviewed AWS SDK version and the SDK's default credential provider.

Use IMDSv2 when supported by the lab. Test credential retrieval from inside the backend container before relying on the image workflow. A bridge-networked container may need a metadata response hop limit of 2. Instance-profile permissions belong to the instance. Verify what container processes can reach metadata and document any controls the team applies.

## Validation

1. Verify the EC2 principal and record the observed role. Demonstrate a real backend upload and retrieval of a synthetic vehicle image using its role. A host CLI check alone does not show that the backend can access S3.
2. Confirm Block Public Access and show that an unsigned request for the test object is denied. Verify that an authorized app request returns the intended object.
3. Where permitted, test a safe denied action using only resources the team is authorized to test, and record the caller, action, expected denial and actual response. Keep evidence of any lab restriction on versioning, identifier visibility or an IAM test, and obtain any course approval required for alternate evidence.

[AWS IAM roles for EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) · [S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) · [S3 Gateway Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
