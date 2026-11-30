
# AWS Monitoring & Alerting System

## Project Overview
Built an AWS monitoring and alerting system to monitor EC2 CPU utilization using Amazon CloudWatch and send automated email notifications through Amazon SNS when CPU usage exceeds a defined threshold.

## Architecture

```mermaid
flowchart TD
    A[Amazon EC2 - monitoring-server] -->|CPUUtilization Metric| B[Amazon CloudWatch]
    B --> C{CPU > 70%}
    C -->|Yes| D[CloudWatch Alarm]
    D --> E[Amazon SNS]
    E --> F[Email Notification]
    C -->|Normal| G[Alarm OK]
    H[IAM Role] --> I[Systems Manager Session Manager]
    I --> A
    B --> J[CloudWatch Dashboard]
```

AWS Systems Manager Session Manager was used to securely access and manage the EC2 instance without SSH.

## AWS Services Used
- Amazon EC2 – Virtual server hosting
- Amazon CloudWatch – CPU monitoring, metrics, alarms and dashboard
- Amazon SNS – Email notifications
- AWS IAM – Role-based access permissions
- AWS Systems Manager (SSM) – Secure instance access through Session Manager

## Implementation

### 1. EC2 Setup
- Launched an Amazon Linux 2023 EC2 instance.
- Configured the instance for monitoring.
- Attached an IAM role to enable Systems Manager access.

### 2. Secure Access with Systems Manager
- Configured the IAM role using AmazonSSMManagedInstanceCore.
- Connected to the EC2 instance using Session Manager.

### 3. CloudWatch Monitoring
- Monitored EC2 CPUUtilization.
- Configured a CloudWatch alarm.
- Set the threshold to CPU utilization greater than 70%.
- Configured the evaluation period to 5 minutes.

### 4. SNS Notifications
- Configured an SNS topic for CloudWatch alarm notifications.
- Added and confirmed an email subscription.
- Connected the SNS notification action to the CloudWatch alarm.

### 5. CPU Stress Testing
- Installed the stress testing utility on Amazon Linux.
- Generated CPU load to test alarm functionality.
- Verified that the CloudWatch alarm changed to In alarm.
- Verified that an SNS email notification was received.
- Stopped the stress test and verified that the alarm returned to OK.

### 6. CloudWatch Dashboard
- Created a CloudWatch dashboard.
- Added an EC2 CPUUtilization graph for monitoring.

## Alarm Configuration

| Configuration | Value |
|---|---|
| Metric | CPUUtilization |
| Statistic | Average |
| Threshold | Greater than 70% |
| Evaluation Period | 5 minutes |
| Datapoints to Alarm | 1 out of 1 |
| Notification | Amazon SNS Email |
| Alarm Name | EC2-CPU-High-monitoring-server |

## Project Outcome
- Successfully monitored EC2 CPU utilization.
- Triggered an alarm during CPU stress testing.
- Received an email alert through Amazon SNS.
- Verified alarm recovery after CPU utilization returned to normal.
- Created a CloudWatch dashboard for CPU monitoring.

## Skills Demonstrated
AWS | EC2 | CloudWatch | SNS | IAM | Systems Manager | Linux | Monitoring | Alerting | Troubleshooting

## Author
Sanket Kuchekar
## Project Screenshots

### CloudWatch Alarm
![CloudWatch Alarm](cloudwatch-alarm.png)

### CloudWatch Dashboard
![CloudWatch Dashboard](cloudwatch-dashboard.png)

### SNS Email Alert
![SNS Email Alert](sns-email-alert.png)
