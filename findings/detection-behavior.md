\# Detection Behavior



\## Objective



This module explains how malicious IAM activity is detected using AWS native services.



\## Detection Architecture



The detection pipeline is based on the following components:



\- AWS CloudTrail (log source)

\- Amazon EventBridge (event filtering)

\- AWS Lambda (automated remediation trigger)



\## Detection Flow



1\. An IAM action is performed (e.g., CreateUser)

2\. CloudTrail records the API call

3\. EventBridge evaluates the event against defined rules

4\. If matched, the event is forwarded to a Lambda function

5\. Lambda executes remediation (user deletion)



\## Monitored Events



The system is configured to detect the following IAM actions:



\- CreateUser

\- CreateAccessKey

\- AttachUserPolicy

\- PutUserPolicy



These actions are commonly used during persistence and privilege escalation attempts.



\## Event Pattern Example



Below is an example EventBridge rule pattern used to detect IAM user creation:



```json

{

&#x20; "source": \["aws.iam"],

&#x20; "detail-type": \["AWS API Call via CloudTrail"],

&#x20; "detail": {

&#x20;   "eventName": \["CreateUser"]

&#x20; }

}





Detection Characteristics



Near real-time detection (seconds latency)



Fully serverless architecture



No agent required on EC2 instances



Native AWS integration



Observed Behavior



During testing:



IAM user creation was logged in CloudTrail



EventBridge rule matched the event



Lambda function was triggered automatically



Remediation executed successfully



Security Impact



This detection mechanism provides:



rapid identification of malicious IAM activity



automated response capability



reduced dwell time for attackers



improved cloud security visibility



Limitations



relies on correct EventBridge rule configuration



may generate false positives if not filtered properly



does not prevent the initial action (only reacts)



Conclusion



The detection pipeline effectively identifies IAM-based attack patterns and enables immediate remediation through automation.

