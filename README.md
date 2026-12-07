# AWS EC2 Termination Monitoring and Email Notification

## Project Overview
This project demonstrates how to monitor EC2 instance termination events using AWS CloudTrail and Amazon CloudWatch. A CloudWatch Logs Metric Filter identifies termination events and converts them into a custom metric. A CloudWatch Alarm monitors the metric and triggers an Amazon SNS notification when an EC2 termination event is detected.

## Objectives
- Monitor EC2 termination activities.
- Capture AWS API events using CloudTrail.
- Store and monitor event logs using CloudWatch Logs.
- Create a Metric Filter to identify EC2 termination events.
- Configure a CloudWatch Alarm to detect termination activities.
- Send email notifications through Amazon SNS.

## AWS Services Used
- **Amazon EC2:** Provides the virtual server instances.
- **AWS CloudTrail:** Records EC2 API activities, including termination events.
- **Amazon CloudWatch Logs:** Stores and monitors CloudTrail event logs.
- **CloudWatch Metric Filter:** Extracts EC2 termination events from log data and creates a custom metric.
- **CloudWatch Alarm:** Monitors the custom metric and triggers an alarm when the configured threshold is reached.
- **Amazon SNS:** Sends email notifications when the alarm is triggered.

## Architecture Workflow
1. An EC2 instance termination event occurs.
2. AWS CloudTrail records the termination API activity.
3. CloudTrail delivers the event logs to CloudWatch Logs.
4. A CloudWatch Logs Metric Filter identifies the EC2 termination event.
5. The matching event increments a custom CloudWatch metric.
6. A CloudWatch Alarm monitors the metric.
7. When the alarm threshold is reached, Amazon SNS sends an email notification to the subscribed email address.
   [Click to view workflow](Screenshots/cloudwatch%20arch.png)

## Implementation Steps
1. Configure AWS CloudTrail to capture management events.
2. Create a CloudWatch Log Group for CloudTrail logs.
3. Configure CloudTrail to deliver logs to the CloudWatch Log Group.
4. Create a Metric Filter to identify `TerminateInstances` events.
5. Create a custom metric in CloudWatch.
6. Configure a CloudWatch Alarm using the custom metric.
7. Create an SNS topic and subscribe an email address.
8. Connect the SNS topic to the CloudWatch Alarm.
9. Test the setup by terminating a test EC2 instance and checking the notification.

## Expected Outcome
When an EC2 instance termination event is recorded, the Metric Filter detects it, the CloudWatch Alarm changes state based on the configured threshold, and SNS sends an email notification.

## Conclusion
This project demonstrates how AWS monitoring and notification services can be integrated to track EC2 termination activities. It helps improve infrastructure monitoring, security awareness, and operational visibility.

## Project Screenshots
![click to view](Screenshots/Alert%20msg.png)


## Key Learning Outcomes
- Monitoring AWS API activities using CloudTrail.
- Configuring CloudWatch Logs and Metric Filters.
- Creating custom CloudWatch metrics and alarms.
- Integrating CloudWatch with SNS for email notifications.
- Understanding event-based monitoring in AWS.
