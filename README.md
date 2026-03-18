# AWS IAM Attack Detection & Automated Remediation Lab

## 🚨 Overview

This project simulates a real-world IAM attack scenario and demonstrates how malicious activity can be detected and automatically remediated using AWS-native services.

An attacker attempts to establish persistence through IAM user creation and privilege escalation — the system detects and neutralizes the threat in near real-time.

---

## 🏗 Architecture

CloudTrail → EventBridge → Lambda → IAM Remediation

- CloudTrail logs IAM API calls  
- EventBridge filters suspicious events  
- Lambda executes automated response  

---

## ⚔️ Attack Simulation

The attack was executed from an EC2 instance using an elevated IAM role (`ec2-admin-role`).

Actions performed:

- Create IAM user (`evil-user`)
- Attempt access key creation
- Attempt privilege escalation via policy attachment

```bash
aws iam create-user --user-name evil-user

🧠 Detection Logic

Suspicious IAM activity is detected via EventBridge rules based on CloudTrail events.

Monitored API calls:

CreateUser

CreateAccessKey

AttachUserPolicy

PutUserPolicy

Example rule:
{
  "source": ["aws.iam"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventName": ["CreateUser"]
  }
}🤖 Automated Remediation

Once detected:

Event is sent to Lambda

Username is extracted

IAM user is deleted immediately

iam.delete_user(UserName=username)
📊 Results

IAM user creation initially succeeded

Detection triggered within seconds

User automatically deleted

Persistence attempts failed

👉 Attacker could not maintain access

🔐 Security Impact

Real-time IAM threat detection

Automated incident response

Reduced attacker dwell time

Fully serverless architecture

⚠️ Limitations

False positives possible without filtering

Initial action is not prevented (reactive model)

Requires strict IAM permission design

📁 Project Structure
notes/
  attack-simulation.md
  detection-behavior.md
  lambda-remediation.md

findings/
  attack-results.md

scripts/
  lambda_function.py
  lambda-remediation-policy.json
  trust-policy.json
🧩 Conclusion

This lab demonstrates a practical approach to detecting and responding to IAM-based attacks using AWS-native tooling.

It highlights how automation can significantly reduce risk in cloud environments.

