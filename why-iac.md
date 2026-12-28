# Why Infrastructure as Code

Five infrastructure tasks that are usually done by hand in the AWS console, what goes wrong when they are, and how each looks when it is described as code instead.

| # | Task | Manual steps today | What can go wrong | Declarative version (what Terraform would be told) |
|---|------|--------------------|-------------------|----------------------------------------------------|
| 1 | Create an S3 bucket for logs | Console → S3 → Create bucket → type name → pick region → tick options → Create | Public access left open; versioning or encryption forgotten; no tags, so nobody knows who owns it; dev and prod buckets end up with different settings | "There should be a bucket `app-logs-dev` in ap-south-1 with versioning on, encryption on, all public access blocked, and tags `env=dev`, `owner=platform`." |
| 2 | Launch an EC2 server for a developer | Console → EC2 → Launch → choose AMI → choose type → pick subnet and security group → key pair → Launch | Wrong region or instance size (big bill); old AMI with no patches; forgotten after the project ends and keeps costing money; no record of why it exists | "There should be one `t3.micro` server called `dev-alice` from the latest Amazon Linux 2023 image, in the private subnet, with tags `owner=alice`, `expires=2027-01-31`." |
| 3 | Open a port in a security group | Console → EC2 → Security groups → find group → Edit inbound → Add rule → port, source → Save | Source set to `0.0.0.0/0` "just for testing" and never closed; rule added to the wrong group; no review and no history of who opened it or why | "Security group `web` should allow TCP 443 from `0.0.0.0/0` and TCP 22 only from the office IP `203.0.113.10/32`, and nothing else." |
| 4 | Create an IAM role for an application | Console → IAM → Roles → Create → trusted entity → attach policies → name → Create | `AdministratorAccess` attached because it was quicker; permissions grow over time and are never removed; impossible to see what changed and when | "There should be a role `app-reader` that only EC2 can assume, allowed only `s3:GetObject` on bucket `app-data-prod`." |
| 5 | Add a DNS record | Console → Route 53 → Hosted zone → Create record → name, type, value, TTL → Create | Typo in the IP or name takes the site down; old records pointing at deleted servers stay forever; no rollback if it breaks | "Hosted zone `example.com` should have an A record `api.example.com` pointing at the load balancer `api-prod`, TTL 300." |

## What all five have in common

- **Repeatable:** written once, the same code builds dev and prod identically.
- **Reviewable:** every change is a pull request with a `terraform plan` showing exactly what will happen.
- **Versioned:** Git shows who changed what, when and why, and lets you roll back.
- **Self-documenting:** the code is an up-to-date list of what exists.
- **Recoverable:** if something is deleted, `terraform apply` puts it back.

