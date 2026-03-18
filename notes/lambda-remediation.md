\# Lambda Remediation



\## Objective



This module implements an automated remediation mechanism that responds to malicious IAM activity by deleting unauthorized users.



\## Trigger Mechanism



The remediation process is triggered by EventBridge rules that monitor CloudTrail logs.



When specific IAM actions are detected (e.g., CreateUser), the event is forwarded to a Lambda function.



\## Lambda Function Role



The Lambda function is responsible for:



\- identifying suspicious IAM users

\- deleting unauthorized users immediately

\- preventing persistence mechanisms such as access keys or policy attachments



\## Logic Overview



The Lambda function performs the following steps:



1\. Receive event from EventBridge

2\. Extract IAM username from event details

3\. Call AWS IAM API to delete the user

4\. Log the remediation action



\## Example Pseudocode



```python

import boto3



def lambda\_handler(event, context):

&#x20;   iam = boto3.client('iam')

&#x20;   

&#x20;   username = event\['detail']\['requestParameters']\['userName']

&#x20;   

&#x20;   iam.delete\_user(UserName=username)

&#x20;   

&#x20;   return {

&#x20;       'status': 'user deleted'

&#x20;   }Observed Behavior



During testing:



malicious IAM user was created



EventBridge detected the activity



Lambda function was triggered automatically



IAM user was deleted within seconds



Security Impact



This approach provides:



real-time response to IAM threats



automatic containment of compromised identities



reduced need for manual intervention



improved cloud security posture



Limitations



false positives may lead to deletion of legitimate users



requires careful event filtering



Lambda permissions must be tightly controlled



Conclusion



Lambda-based remediation significantly improves response time and prevents attackers from establishing persistence in the environment.



