# Highly available WordPress on AWS (CloudFormation)

A WordPress site I deployed with one CloudFormation template: load-balanced web servers across two Availability Zones, a private MySQL database, and HTTPS through CloudFront with no custom domain.

Live demo (may be torn down to save cost): https://d12zaa0vj90r9z.cloudfront.net

![Live site over HTTPS](screenshots/01-live-site-https.png)

## Architecture

```
Visitor ──HTTPS──> CloudFront ──HTTP──> Application Load Balancer
                                              │
                         ┌────────────────────┴────────────────────┐
                    EC2 (AZ a)                               EC2 (AZ b)
                    Auto Scaling group: 1–5 instances, CPU target 60%
                         └────────────────────┬────────────────────┘
                                              │ port 3306 only
                                   RDS MySQL (private, no public IP)
```

## Why each piece is there

| Piece | Problem it solves | Trade-off |
|---|---|---|
| CloudFormation | The whole stack is code: repeatable, reviewable, and deleted in one click | More setup up front than clicking through the console |
| Application Load Balancer | One entry point; sends traffic only to healthy servers | Hourly cost even when idle |
| Auto Scaling group (2 AZs) | A server or an AZ can fail and the site stays up; adds servers under load | Needs a health check that matches the app (I used `/`, 200–399) |
| Launch template + user data | Every new server builds itself the same way (Apache, PHP, WordPress) | Boot takes a few minutes |
| RDS MySQL, private | Managed backups and patching; no route from the internet to the data | Single-AZ here to stay in the Free plan; Multi-AZ is one parameter away |
| Chained security groups | Internet → ALB only; ALB → web only; web → DB only | Each layer has to be opened on purpose |
| IAM role + Session Manager | Shell access with no SSH key and no port 22 open | Needs the SSM agent (included in Amazon Linux 2023) |
| CloudFront | HTTPS with its default certificate, no domain needed | Must not cache WordPress pages: CachingDisabled + AllViewer policies |

## What broke, and how I fixed it

1. **Key pair didn't exist.** The sample template required an EC2 key pair. I removed SSH and used Session Manager instead.
2. **RDS size not allowed on the Free plan.** The sample used `db.t2.small`. I rewrote the template for `db.t3.micro` / `db.t4g.micro` and gp2 storage (20 GB minimum).
3. **Launch configurations are blocked on new accounts.** I replaced the launch configuration with a launch template and moved to Amazon Linux 2023 (AMI from SSM Parameter Store, so it is never outdated).
4. **Mixed content after adding HTTPS.** WordPress still generated `http://` links, because CloudFront talks to the ALB over HTTP. Fix in `wp-config.php`:

```php
$_SERVER['HTTPS'] = 'on';
define('WP_HOME', 'https://<distribution>.cloudfront.net');
define('WP_SITEURL', 'https://<distribution>.cloudfront.net');
```

## Proof

| | |
|---|---|
| Stack created | ![](screenshots/02-stack-create-complete.png) |
| 13 resources | ![](screenshots/03-stack-resources.png) |
| Outputs | ![](screenshots/04-stack-outputs.png) |
| CloudFront distribution | ![](screenshots/05-cloudfront-distribution.png) |
| Private RDS database | ![](screenshots/06-rds-database.png) |
| Healthy target | ![](screenshots/07-target-group-healthy.png) |

## Deploy it yourself

1. CloudFormation → Create stack → Upload `wordpress-multi-az.yaml`.
2. Pick your VPC and at least two subnets in different AZs; set a DB password.
3. Acknowledge IAM capabilities and create. Wait about 10–15 minutes.
4. Open the `WebsiteURL` output and finish the WordPress setup.
5. Optional HTTPS: create a CloudFront distribution with the ALB as an HTTP-only origin, Redirect HTTP to HTTPS, all HTTP methods, CachingDisabled, AllViewer. Then add the `wp-config.php` lines above.

## Cost and teardown

This is not free to leave running: the ALB, EC2 and RDS bill by the hour (roughly US$1–2 a day at this size, an estimate). To remove everything:

1. CloudFront → disable the distribution, wait, then delete it.
2. CloudFormation → delete the stack (the template sets the database to delete with it).

Template validated with `cfn-lint`.
