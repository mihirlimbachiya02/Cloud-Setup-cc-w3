# Week 3: Design a Cloud Setup

Cloud design for a small online store with about 1,000 visitors a day.

## Contents
| File | Description |
|---|---|
| `Week3_Cloud_Setup_Mihir.docx` | Report: assumptions, diagram, service choices, explanation, cost estimate, insights |
| `architecture.drawio` | Editable diagram (open at https://app.diagrams.net) |
| `architecture.png` | Exported diagram used in the report |

## Design summary
- **Users and DNS:** Amazon Route 53
- **Load balancer:** Application Load Balancer
- **Web servers:** EC2 t3.small in an Auto Scaling group (min 2, max 4, target 50% CPU)
- **Database:** RDS for MySQL, Multi-AZ
- **File storage:** Amazon S3
- **Backups:** RDS automated backups (7 days), S3 versioning, snapshot copy to the Hyderabad region

## Assumptions
5 page views per visit, 15% of traffic in the busiest hour, about 30 requests per page, 1.5 MB per page, 500 products with 3 images each.

Azure equivalents are listed in the report (Application Gateway, Virtual Machine Scale Sets, Azure Database for MySQL, Blob Storage, Azure Backup).
