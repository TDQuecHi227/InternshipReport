---
title: "Week 11 Worklog"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Implement and deploy `StorageStack` and `IamStack` with AWS CDK in `us-east-1`.
* Configure S3 Inventory (Parquet) and Storage Class Analysis (CSV).
* Grant read-only IAM access and create an IAM group and users for the team.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Write `StorageStack` (source and reporting buckets, encryption, public access block) | 12/07/2026 | 12/07/2026 | <https://docs.aws.amazon.com/cdk/> |
| 2 | - Configure S3 Inventory (Parquet) and Storage Class Analysis (CSV) via `configure_inventory.py` | 12/08/2026 | 12/08/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory.html> |
| 3 | - Write `IamStack`: read-only policies, IAM group and users for the team | 12/09/2026 | 12/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/> |
| 4 | - Deploy `StorageStack` and `IamStack` (`cdk deploy`) and verify resources in the console <br> - Write deployment notes (`DEPLOYMENT.md`) | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/cdk/> |
| 5 | - Support teammates with access issues <br> - Draw the AWS architecture diagram on draw.io | 12/11/2026 | 12/11/2026 | <https://app.diagrams.net/> |

### Week 11 Achievements:

* Deployed `StorageStack` and `IamStack` successfully in `us-east-1`.
* Enabled S3 Inventory (Parquet) and Storage Class Analysis (CSV) for lifecycle analysis.
* Gave the team least-privilege access through an IAM group and users.
