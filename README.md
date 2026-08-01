# Enterprise Load Balancing & High Availability — AWS

A production-style, multi-AZ, self-healing web tier built on AWS using the Console — Application Load Balancer, Auto Scaling Group, and a hardened networking layer. Built as a hands-on demonstration of enterprise AWS architecture patterns: no single point of failure, automated recovery, and least-privilege access.

## Architecture

```
                     Internet
                        |
          Application Load Balancer (ALB)
           [public subnets, 2 AZs: ap-south-1a / 1b]
                    /            \
        Auto Scaling Group (EC2 web servers, Apache)
         [public subnets, spread across 2 AZs]
                    \            /
              Target Group (health-checked)
```

- **VPC**: `10.0.0.0/16` across 2 Availability Zones (`ap-south-1a`, `ap-south-1b`), 2 public + 2 private subnets, 1 Internet Gateway, 2 NAT Gateways (one per AZ)
- **Application Load Balancer**: internet-facing, spans both public subnets, routes HTTP:80 to a target group
- **Auto Scaling Group**: desired 2 / min 2 / max 4 instances, target-tracking scaling on 50% average CPU, ELB-based health checks (not just EC2 status checks)
- **Target Group**: health checks every 15s, 2 consecutive failures marks an instance unhealthy and triggers automatic replacement
- **Security**: layered security groups — `alb-sg` accepts HTTP from the internet; `web-sg` accepts HTTP only from `alb-sg` (security-group-chained, not IP-based) and SSH restricted to a single admin IP
- **Instance access**: AWS Systems Manager Session Manager — no open SSH port required, access controlled entirely via IAM (`EC2-SSM-Role`)

## What it demonstrates

- **Load balancing**: refreshing the ALB's public DNS name alternates responses between instances across both AZs
- **Self-healing**: manually terminating an instance triggers automatic detection (ELB health check failure) and replacement within ~1–2 minutes, with zero downtime on the ALB endpoint throughout
- **Elastic scaling**: CPU load above the 50% target triggers automatic scale-out; the group scales back in once load subsides
- **Least-privilege networking**: instances are reachable by the ALB only — never directly from arbitrary IPs — and administrative access uses IAM-based Session Manager rather than exposed SSH keys

## Build steps

Full console walkthrough: [`Enterprise-LB-HA-Project-Guide.md`](./Enterprise-LB-HA-Project-Guide.md)

Rough sequence: VPC → Security Groups → Launch Template → Target Group → Application Load Balancer → Auto Scaling Group → validation.

## Notable real-world debugging (why this isn't just a copy-paste tutorial)

Building this surfaced several non-obvious AWS behaviors, each fixed and documented as part of the process:

- **Launch template versioning**: creating a new template version does not make it the default automatically, and an Auto Scaling Group set to "Default version" can still reference a stale version if the default wasn't explicitly re-pointed — traced via Instance Refresh history and instance launch timestamps
- **IMDSv2 metadata calls**: Amazon Linux 2023's default IMDSv2-only mode silently rejects unauthenticated `curl` calls to the instance metadata service; fixed by fetching a session token first and passing it as a header on all metadata requests
- **Auto-assign public IP**: subnets with an Internet Gateway route aren't automatically "public" for instance networking purposes — `Auto-assign public IPv4 address` must be explicitly enabled per subnet, otherwise instances launch with no internet access (breaking package installs) and no reachable public IP
- **ELB vs EC2 health checks**: an Auto Scaling Group configured for ELB health checks without an actually-attached, functioning target group produces a self-terminating churn loop — instances launch, fail the health check, get killed, and repeat indefinitely

## What I'd add for a true production deployment

- Multi-region active-passive failover via Route 53 health-checked DNS routing
- HTTPS via an ACM certificate with automatic HTTP→HTTPS redirect on the ALB listener
- AWS WAF in front of the ALB
- Infrastructure as Code (Terraform) instead of manual console configuration, for repeatability and version control
- CloudWatch dashboards and SNS alerting instead of manual console monitoring
- Blue/green deployment via a second target group and weighted listener rules

## Cost

Approximate running cost: ALB (~$0.025/hr + LCU) + 2× t3.micro (free-tier eligible) + 2× NAT Gateway (~$0.09/hr combined — the largest line item). Budget roughly $3–5/day if left running. Delete order for cleanup: Auto Scaling Group (scale to 0, then delete) → Load Balancer → Target Group → NAT Gateways → release Elastic IPs → VPC.

## Tech stack

AWS VPC · EC2 · Application Load Balancer · Auto Scaling Groups · Route 53 · IAM · Systems Manager Session Manager
