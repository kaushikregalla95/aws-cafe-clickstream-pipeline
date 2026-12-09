# CloudWatch Logs Insights queries

All queries run against the `apache/access` log group, which holds one JSON event per website request with geolocation fields (`country`, `region`, `city`, `lat`, `lon`).

## Data validation: top requested pages
Run first over the full time range to confirm the real page names before building widgets.
```
stats count() as hits by request
| sort hits desc
| limit 5
```
Result: `/cafe` 2,899 · `/cafe/menu.php` 1,453 · `/cafe/processOrder.php` 1,074

## Widget 1: cities visiting the menu the most (pie chart)
```
filter request = "/cafe/menu.php"
| stats count() as menupopular by city
| sort menupopular desc
| limit 10
```

## Widget 2: cities placing the most orders (log table)
```
filter request = "/cafe/processOrder.php"
| stats count() as purchases by city
| sort purchases desc
| limit 10
```

## Widget 3: regions visiting the main page the most (pie chart)
```
filter request = "/cafe"
| stats count() as mainvisits by region
| sort mainvisits desc
| limit 10
```

## Widget 4: regions placing the most orders (bar chart)
```
filter request = "/cafe/processOrder.php"
| stats count() as purchases by region
| sort purchases desc
| limit 10
```

## Archiving the log to Amazon S3 (AWS CLI)
```bash
aws s3 cp ~/environment/samplelogs/access_log_geo.log s3://<your-logs-bucket>/
aws s3 ls s3://<your-logs-bucket>/
```
