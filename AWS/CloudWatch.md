**1.**  What is CloudWatch in AWS and why is it used?

Ans:  CloudWatch is a monitoring and observability service. It is used to collect data like metrics and logs, and also helps in monitor resource health, 
and automate actions based on that data (like scaling or triggering notifications or sending alarms).

**2**  What are metrics in CloudWatch?

**Ans**:  In CloudWatch, metrics are time‑series data points that measure the performance of AWS resources or applications. Metrics are organized into namespaces and dimensions, 
and they can be used to set alarms, visualize dashboards, and trigger automated actions. They’re essential for monitoring, troubleshooting, and optimizing workloads in AWS.
(For example EC2 instances automatically publish metrics like CPU utilization and network traffic, for Lambda throttles, events, invocations etc).

**3**  Diff b/w default and custom metrics?

**Ans**: **Deafult-Metrics** - Default metrics provided automatically by AWS services (EC2, RDS, and Lambda — for example, CPUUtilization or FreeStorageSpace.) at no cost, 
usually in 5-minute intervals. Default metrics require no setup
         **Custom-Metrics** - Custom metrics, on the other hand, are user‑defined and published via the CloudWatch API to track application or business KPIs, 
such as the number of transactions processed. While custom metrics give flexibility but come with additional cost.

**4**  What are CloudWatch Alarms?

**Ans**:  CloudWatch Alarms monitor metrics over a specific-period and trigger actions when thresholds are crossed. For example, I can set an alarm on EC2 CPUUtilization 
to notify me via SNS if usage exceeds 80% for 5 minutes. Alarms can be in OK, ALARM, or INSUFFICIENT_DATA states, and they’re often used to automate scaling or recovery actions. 
They’re essential for proactive monitoring and maintaining system reliability.

**5**  How do you create and configure CloudWatch Alarms?

**Ans**  To create a CloudWatch Alarm, we can create through Console, CLI or IAC. Here you go to the CloudWatch console, select a metric like EC2 CPUUtilization, define a 
threshold condition (e.g., CPU > 80% for 5 minutes), configure actions such as sending an SNS notification or triggering auto‑scaling, and then name and create the alarm. 
The alarm will then monitor the metric and change state to OK, ALARM, or INSUFFICIENT_DATA based on the conditions.


**LOGS and ANALYSIS**

**6**  What are CloudWatch Logs?

**Ans**:  CloudWatch Logs is a service that collects and stores log data from AWS resources and applications. Logs are organized into log groups and streams, and you can 
search, filter, and even create metrics from them. For example, Lambda automatically sends execution logs to CloudWatch Logs, which can then be analyzed using CloudWatch 
Logs Insights. This helps with troubleshooting, monitoring, and compliance.

**7**  How do you monitor application logs using cloudwatch?

**Ans**:  To monitor application logs in CloudWatch, you configure the CloudWatch Logs Agent or use AWS services that automatically send logs. Logs are organized into 
log groups and streams, and you can search or filter them to find issues. You can also create metrics from logs, set alarms to trigger notifications or scaling actions, 
and use CloudWatch Logs Insights for advanced queries. This provides centralized monitoring, troubleshooting, and alerting for applications.

**8**  What is cloudwatch log group and log stream?

**Ans**:  In CloudWatch Logs, a log group is a container for log streams, typically organized by application or resource. 
A log stream is a sequence of log events from a specific source, such as one EC2 instance or one Lambda execution environment. 
For example, a Lambda function has a log group, and each execution environment creates its own log stream. Log groups help organize logs, while log streams provide the detailed, time‑ordered events.

**9**   How do you analyze logs using CloudWatch Insights?

**Ans**   CloudWatch Logs Insights is a query tool that lets you analyze log data interactively. You select a log group, run SQL‑like queries to filter and aggregate logs, and visualize results. For example, you can filter for error messages or count the number of failed requests per minute. This makes it easy to troubleshoot issues and monitor application behavior in real time.

**10**  What is log retention policy in CloudWatch?

**Ans**   In CloudWatch, a log retention policy determines how long logs are stored in a log group before being deleted. By default, logs are kept indefinitely, but you can configure retention from 1 day up to 10 years or never expire. This helps balance cost management with compliance needs. For example, you might keep application logs for 30 days for troubleshooting, but security audit logs for 1 year.
