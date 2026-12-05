# CC07 — Storage Decision for Car-Calling

**Hoda Mahmoud Saad · Proposed · [Issue #66](https://github.com/Basmala-ElKady/CloudOps-Platform/issues/66)**

**Current [CODE 1].** Compose mounts `mongodb_data` at `/data/db`. Mongoose stores users, cars and bookings. Multer buffers uploads (5 MiB per file). Create/update stores Base64 data URLs in `Car.images[].url`; reads return them. The schema also has `publicId`, `isPrimary` and `alt`. Cloudinary appears in legacy documentation and schema comments; the inspected upload path uses Base64.

| Criterion | Amazon EBS gp3 | Amazon S3 Standard | Car-Calling implication |
| --- | --- | --- | --- |
| Access [2, 3] | Filesystem on blocks; random reads/writes | Object GET/PUT | MongoDB needs a live filesystem; photos suit objects. |
| Persistence [1–3] | Survives EC2 stop/start; termination follows `DeleteOnTermination` | Independent of EC2 and Docker | A retained Docker volume survives container recreation; EBS is the backing device in the proposal. |
| Durability [2, 3] | Single AZ; 99.8–99.9% per volume annually | Multi-AZ; 99.999999999% of objects annually | AWS design targets use different units. Availability concerns access; backups enable recovery. |
| Sharing [2–4] | One EC2 attachment in the same AZ | Authenticated API; Block Public Access | Keep MongoDB internal and serve photos through Express. |
| Cost [4] | Provisioned GB-month | Stored GB-month plus requests | Size database capacity and image usage independently. |

| Alternative | Suitability |
| --- | --- |
| A · EBS only | Viable and simple. Embedded photos grow MongoDB; filesystem photos avoid that growth but share host capacity and recovery. |
| B · S3 only | Requires redesign. Object APIs cannot back MongoDB’s live files. |
| **C · EBS + S3** | **Selected.** Preserves MongoDB’s filesystem and separates photo scaling, access and recovery. |

**Decision [DESIGN 4].** Express → internal MongoDB → dedicated 50 GB gp3 host mount bound to `/data/db`. Express uses the AWS SDK (`LabRole` via `LabInstanceProfile`) to store synthetic photos in private S3 Standard with Block Public Access. Express authorizes retrieval and serves images without sharing AWS credentials. MongoDB retains keys and metadata, shrinking documents and backups. Base64 expands bytes by ~33% (theoretical, 4 bytes per 3).

**Cost [EST 4].** `us-east-1`, full month: 50 GB × $0.08 + 5 GB × $0.023 = **$4.12/month** rounded. At 50 GB each, storage alone is $4.00 vs. $1.15. Excludes snapshots, extra IOPS/throughput, requests, retained versions and transfer.

**Limits and validation [PENDING].** Single EC2/AZ database. Migrate embedded images, reconcile missing/orphaned objects and coordinate restores. Verify lab IAM permissions. Test same-volume stop/start persistence, backend photo upload/retrieval, anonymous denial and recovery. Quiesce MongoDB before snapshotting. Enable S3 Versioning if permitted to recover overwritten/deleted photos [2, 3]. Benchmarks pending.

**Evidence** · Accessed 5 December 2026  
[1] **CODE** `20e5bd3a9d07` · [Compose](https://github.com/HodaMahmoud-2005/Car-Calling/blob/20e5bd3a9d0781156fe83d6eccfbd80e551d6423/docker-compose.yml), [upload](https://github.com/HodaMahmoud-2005/Car-Calling/blob/20e5bd3a9d0781156fe83d6eccfbd80e551d6423/backend/src/middleware/upload.middleware.js), [service](https://github.com/HodaMahmoud-2005/Car-Calling/blob/20e5bd3a9d0781156fe83d6eccfbd80e551d6423/backend/src/services/car/carService.js), [schema](https://github.com/HodaMahmoud-2005/Car-Calling/blob/20e5bd3a9d0781156fe83d6eccfbd80e551d6423/backend/src/models/Car.js)  
[2] **DOC** · [gp3](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html), [termination](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/preserving-volumes-on-termination.html), [snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-creating-snapshot.html), [Docker volumes](https://docs.docker.com/engine/storage/volumes/)  
[3] **DOC** · [S3 Standard](https://aws.amazon.com/s3/faqs/), [versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html), [public access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)  
[4] **DESIGN** · [DD-02 and baseline](design-decisions.md), [IAM](iam-design.md) · **DOC** [EBS pricing](https://aws.amazon.com/ebs/pricing/), [S3 pricing](https://aws.amazon.com/s3/pricing/)
