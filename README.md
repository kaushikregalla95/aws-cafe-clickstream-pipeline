# ☕ Café Clickstream Analytics: Cloud Data Pipeline on AWS

An end-to-end clickstream pipeline for a café's online ordering website. Apache access logs from an EC2 web server are streamed to **Amazon CloudWatch Logs** as structured JSON, enriched with geolocation, analysed with **CloudWatch Logs Insights**, visualised on a **CloudWatch dashboard** and archived in an **Amazon S3** data lake for SQL analysis.

*AWS Academy Cloud Data Pipeline Builder (ACCAP4) · MSc Data Science, University of Europe for Applied Sciences, Potsdam · July 2026 · presented as part of a 5-person team showcase*

## 🎯 Business problem
The café's website produces constant visitor activity, but the owner had no visibility into which pages are popular, where visitors come from or where orders are placed. The goal: capture the web logs automatically, store them cheaply and durably, and turn them into insights that support a decision on **where to open new locations**.

## 🏗️ Architecture

```mermaid
flowchart LR
    V[Website visitors] --> EC2
    subgraph VPC[VPC · public subnet · security group]
        EC2[Amazon EC2<br/>Apache + PHP café site]
    end
    EC2 -- CloudWatch agent<br/>JSON log events --> CWL[CloudWatch Logs<br/>apache/access]
    CWL --> LI[Logs Insights<br/>queries]
    LI --> DB[CloudWatch dashboard<br/>4 widgets]
    EC2 -- AWS CLI --> S3[(Amazon S3<br/>raw log data lake)]
    S3 -.-> GL[AWS Glue<br/>Data Catalog]
    GL -.-> ATH[Amazon Athena<br/>SQL]
    ATH -.-> QS[Amazon QuickSight]
```
Full diagram: [Cafe_Clickstream_Architecture_Diagram.pdf](Cafe_Clickstream_Architecture_Diagram.pdf). Solid lines were implemented in this project. Dashed lines (Glue, Athena, QuickSight) are the target design for SQL analysis of the S3 data lake.

## ⚙️ What I built
| Phase | Work |
|---|---|
| 1. Planning & cost | 12-month estimate with the AWS Pricing Calculator: **$22.73/month, $272.76/year, $0 upfront** |
| 2. Network & security | VPC, public subnet, internet gateway, security group restricted to web traffic, IAM instance role with least privilege |
| 3. Web server | EC2 instance running the café website on Apache + PHP |
| 4. Log shipping | Installed and configured the CloudWatch agent to tail `/var/log/www/access/access_log` and publish each request as a JSON event to the `apache/access` log group |
| 5. Streaming | Verified events arriving in CloudWatch Logs in near real time |
| 6. Analysis | Logs Insights queries on page popularity (e.g. 74,928 menu-page records matched) |
| 7. Geo insights | Ingested **~381,000 geo-enriched log events** (country, region, city, latitude, longitude), built a 4-widget dashboard and archived the log to S3 |

## 📊 Dashboard: `cafe-dashboard`
| Widget | Question | Chart |
|---|---|---|
| 1 | Which cities view the menu most? | Pie chart |
| 2 | Which cities place the most orders? | Log table |
| 3 | Which regions visit the main page most? | Pie chart |
| 4 | Which regions place the most orders? | Bar chart |

All queries are in [`queries/cloudwatch_logs_insights.md`](queries/cloudwatch_logs_insights.md).

## 💡 Key findings
- **Top pages:** `/cafe` (2,899 hits), `/cafe/menu.php` (1,453), `/cafe/processOrder.php` (1,074 orders)
- **Strongest market: England.** London led both menu views (84) and orders (57), followed by Whitehall (75 views, 56 orders)
- **Next markets:** US regions (Ohio, Illinois, California, New York) and Asian cities (Beijing, Chiyoda/Tokyo)
- **Recommendation:** England (London) is the strongest candidate for a new café location

## 💰 Cost estimate (us-east-1, 24/7, On-Demand)
| Service | Configuration | Monthly | 12 months |
|---|---|---|---|
| Amazon EC2 | t3.small, Linux, 30 GB EBS | $17.58 | $210.96 |
| Amazon CloudWatch | 10 GB logs ingested, 10 GB scanned, 1 dashboard | $5.10 | $61.20 |
| Amazon S3 | ~1 GB Standard storage + requests | $0.05 | $0.60 |
| IAM, VPC, subnet, IGW, security group | No charge | $0.00 | $0.00 |
| **Total** | | **$22.73** | **$272.76** |

Full AWS Pricing Calculator export: [Cost_Estimate.pdf](Cost_Estimate.pdf)

## 🛠️ Tech stack
AWS EC2 · Amazon CloudWatch Logs & Logs Insights · CloudWatch Agent · CloudWatch Dashboards · Amazon S3 · VPC · IAM · AWS CLI · AWS Pricing Calculator · Linux · Apache · PHP

## 📚 What I learned
- Shipping logs as **structured JSON** makes every field (city, request, status) directly queryable without a separate parsing step.
- **Validate the data before building widgets:** a full-range query first confirmed the real page names (`/cafe/processOrder.php` as the purchase endpoint), which avoided empty charts.
- CloudWatch is great for near-real-time monitoring; **S3 + Glue + Athena** is the cheaper, scalable path for long-term SQL analysis.

## 👤 Author
**Kaushik Reddy Regalla** · MSc Data Science, University of Europe for Applied Sciences · [LinkedIn](https://www.linkedin.com/in/kaushik-reddy-regalla/)
