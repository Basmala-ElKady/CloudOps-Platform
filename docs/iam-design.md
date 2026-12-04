# Car Calling IAM design

**Status** Proposed for CC05. The effective permissions of the course's `LabRole` are unverified until the team checks the Learner Lab.

## Permission matrix

| Actor | Required access | Scope and credential source |
| --- | --- | --- |
| Infrastructure operator | Inspect and provision course VPC components, EC2 instances, security groups and EBS. Attach the sanctioned instance profile where permitted. | Use the Learner Lab console or its temporary credentials. Use the designated Region and name or tag project resources where supported. Verify permission to attach the profile with the lab or instructor. |
| Storage operator | Configure bucket versioning, Block Public Access and encryption. Inspect object versions. Create or restore EBS snapshots and remove project resources during cleanup. | Use the lab operator session. Keep provisioning, version recovery and cleanup out of ordinary application access. |
| Express API on EC2 | `s3:PutObject` and `s3:GetObject` for listing photos | Desired resource scope is `arn:aws:s3:::<bucket>/listing-photos/*`. Use the AWS SDK's default credential provider with `LabInstanceProfile` / `LabRole`. |
| Browser user | Retrieve an approved listing photo | Express checks the application user's access and then serves the photo or returns a short-lived presigned GET URL. The browser receives no AWS credentials. |

The workload does not require `s3:ListBucket` if MongoDB stores exact object keys. Grant delete or list permissions only if an implemented workflow requires them. The design assumes S3-managed encryption (SSE-S3). Keep Block Public Access enabled and use synthetic images. Treat presigned URLs as bearer links and exclude them from evidence.

## Learner Lab adaptation

Use the pre-provisioned instance profile when creating a narrower role or policy is restricted. Document the desired scope separately from what the existing role actually permits. An instance profile belongs to the EC2 host. Other processes or containers that can reach its metadata endpoint may be able to use the same role. Require IMDSv2, verify credential retrieval inside the backend, and limit metadata reachability from other containers where the host and lab permit it. A hop limit of 2 may be needed on Docker bridge networks.

Use a least-privilege workload policy if the instructor and account allow one. Avoid committing access keys, session tokens, private keys, MongoDB credentials and signing secrets.

## Verify and submit

1. Identify the effective AWS principal without printing credentials. Run `aws sts get-caller-identity` from the EC2 host, then verify an SDK upload and download through the backend. A successful host CLI call alone does not prove that the container can obtain role credentials.
2. Demonstrate an authorized PUT and GET on a disposable object under `listing-photos/`. Confirm anonymous access is denied. If permitted, demonstrate a denied role action through an instructor-approved test. Use an expected-denial case that does not create or modify resources if it unexpectedly succeeds, such as reading the configuration of an instructor-designated resource that the role should not access.
3. Record the caller's role, requested action and resource, expected outcome, actual result and date. If a role or denied test is restricted, record the lab error and the course-approved equivalent evidence. Remove or redact secrets, signed URLs and headers from screenshots and logs.

[EC2 IAM roles](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) · [S3 actions and resources](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazons3.html) · [S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
