---
title: "Worklog Tuần 11"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Viết và triển khai `StorageStack` và `IamStack` bằng AWS CDK trên `us-east-1`.
* Cấu hình S3 Inventory (Parquet) và Storage Class Analysis (CSV).
* Cấp quyền IAM Read-Only và tạo IAM Group/Users cho nhóm.

### Các công việc cần triển khai trong tuần này:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| ---- | --------- | ------------ | --------------- | -------------- |
| 1 | - Viết `StorageStack` (bucket nguồn và bucket báo cáo, mã hóa, chặn public access) | 07/12/2026 | 07/12/2026 | <https://docs.aws.amazon.com/cdk/> |
| 2 | - Cấu hình S3 Inventory (Parquet) và Storage Class Analysis (CSV) bằng `configure_inventory.py` | 08/12/2026 | 08/12/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory.html> |
| 3 | - Viết `IamStack`: policy read-only, IAM group và users cho nhóm | 09/12/2026 | 09/12/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/> |
| 4 | - Deploy `StorageStack` và `IamStack` (`cdk deploy`) và kiểm tra tài nguyên trên console <br> - Viết ghi chú triển khai (`DEPLOYMENT.md`) | 10/12/2026 | 10/12/2026 | <https://docs.aws.amazon.com/cdk/> |
| 5 | - Hỗ trợ thành viên khi gặp lỗi quyền truy cập <br> - Vẽ sơ đồ AWS Architecture trên draw.io | 11/12/2026 | 11/12/2026 | <https://app.diagrams.net/> |

### Kết quả đạt được tuần 11:

* Deploy thành công `StorageStack` và `IamStack` trên `us-east-1`.
* Bật S3 Inventory (Parquet) và Storage Class Analysis (CSV) phục vụ phân tích lifecycle.
* Cấp quyền tối thiểu cho nhóm thông qua IAM group và users.
