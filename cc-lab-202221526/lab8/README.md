# Cloud Lab 8 Submission — Cost Estimation

- **Student name:** CHANTHA Mengkong
- **Student ID:** e20221526
- **Date completed:** 26/12/2026
- **Public estimate link:** The link is truncated in the screenshot; add the complete URL from the Share dialog.
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

The estimate contains an Application Load Balancer, Amazon EC2, and Amazon RDS for MySQL in US West (Oregon). The image below shows the RDS configuration; the three services are visible together in the cost summary.

![RDS configuration](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| Service | Monthly cost (USD) | 12-month cost (USD) |
|---|---:|---:|
| Elastic Load Balancing | 51.47 | 617.64 |
| Amazon EC2 | 32.19 | 386.31 |
| Amazon RDS for MySQL | 285.07 | 3,420.84 |
| **Total** | **368.73** | **4,424.76** |

The CSV contains the unrounded EC2 monthly amount of $32.1925. The estimate has no upfront cost; actual charges depend on usage and applicable taxes.

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

The screenshot shows that the estimate was saved, but the full public URL is not visible. The dialog says the link expires after one year.

---

## Questions

### 1. Which service costs the most?

Amazon RDS for MySQL costs the most at **$285.07 per month**. Its configuration uses a `db.m6g.large` instance at full monthly utilization with a Multi-AZ deployment and 100 GB of storage.

### 2. How does Single-AZ change the cost, and what do you lose?

Single-AZ would reduce the RDS cost because it does not maintain the Multi-AZ standby deployment. The exact Single-AZ estimate is not shown in the available evidence, so the savings have not been measured. Choosing Single-AZ loses the standby in another Availability Zone and its automatic failover, reducing availability during an instance or Availability Zone failure.

### 3. Why is daily spike traffic cheaper than two instances all the time?

The estimate runs one baseline instance and adds a second only during the 8-hour 30-minute peak on weekdays. This uses fewer billed instance hours than keeping two instances running continuously, while still providing capacity during the estimated peak.

### 4. Why estimate cost before deployment?

Estimating first helps identify expensive components, compare architecture choices, and plan a budget before resources begin generating charges. The estimate also makes assumptions about usage visible, so they can be adjusted as requirements change.

## AI note

I used an AI assistant to help explain the cost and availability tradeoffs. The cost figures and workload settings were checked against the CSV export and screenshots. The Single-AZ price and complete share URL still need to be checked in AWS Pricing Calculator.
