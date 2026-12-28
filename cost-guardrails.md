# Cost guardrails

My AWS account is **pay-as-you-go**: nothing is free, and every hour a resource exists costs money. These guardrails are set up once, and the checklist at the bottom is run at the end of **every** lab session.

## Set up once

| Guardrail                                                                                 | Where                            | Status |
| ----------------------------------------------------------------------------------------- | -------------------------------- | ------ |
| Root user has MFA and **no access keys**                                                  | Root → Security credentials      | ✅     |
| Zero-spend budget (alert at first cent)                                                   | Billing → Budgets                | ✅     |
| Monthly budget **$10**, alerts on actual and forecasted spend                             | Billing → Budgets                | ✅     |
| Cost Anomaly Detection: Default-Services-Monitor (check Alert subscriptions has my email) | Billing → Cost Anomaly Detection | ✅     |
| Daily identity: IAM Identity Center user with AdministratorAccess permission set          | IAM Identity Center              | ✅     |
| Lab region: **ap-south-1 (Mumbai)** only                                                  | everywhere                       | ✅     |

## How I log in for labs

Temporary keys from the SSO access portal (they start with `ASIA` and expire on their own, ~30 min):

```bash
# paste the macOS/Linux export block from the access portal, then:
export AWS_REGION=ap-south-1
aws sts get-caller-identity
# Arn must contain AWSReservedSSO_AdministratorAccess (never root)
```

Terraform reads the same environment variables, so no keys ever go in `.tf` files.
If the keys expire in the middle of an apply: paste fresh keys and run `terraform apply` again.

## Expensive traps to avoid (approximate, Mumbai)

| Resource                           | Cost if forgotten          |
| ---------------------------------- | -------------------------- |
| NAT Gateway                        | ~$40/month each, even idle |
| Public IPv4 / idle Elastic IP      | ~$3.6/month each           |
| Load balancer                      | ~$18/month +               |
| EKS cluster                        | ~$73/month                 |
| RDS / large EC2                    | $30–70/month +             |
| Orphaned EBS volumes and snapshots | per GB, forever            |

## End-of-session checklist (every time)

- [ ] `terraform destroy` in every lab folder I used today, and the plan said "Destroy complete!"
- [ ] EC2 (ap-south-1): no running instances, no unattached volumes, no Elastic IPs
- [ ] VPC: no NAT gateways
- [ ] EC2 → Load balancers: none
- [ ] RDS: no databases
- [ ] Billing → Bills: nothing unexpected today (also glance at other regions)
- [ ] `unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN`
