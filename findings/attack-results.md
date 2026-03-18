\# Attack Results



\## Summary



This file documents the outcomes observed during the IAM attack simulation and automated remediation tests.



\## Tested Scenario



An attacker operating from an EC2 instance with an attached privileged role attempted to create a malicious IAM user and establish persistence.



\## Actions Performed



The following actions were tested:



\- CreateUser

\- GetUser

\- CreateAccessKey

\- AttachUserPolicy



\## Results



\### 1. User Creation



\- The IAM user was initially created successfully

\- This confirmed that the attached EC2 role had sufficient permissions to perform IAM operations



\### 2. User Validation



\- A follow-up `GetUser` check failed

\- The created user no longer existed



\### 3. Access Key Creation



\- Access key creation failed with `NoSuchEntity`

\- This showed that the user had already been deleted before persistence could be established



\### 4. Policy Attachment



\- Policy attachment failed with `NoSuchEntity`

\- This showed that the attacker could not escalate privileges through the created user



\## Interpretation



The observed behavior indicates that the automated remediation pipeline worked as intended.



The attack workflow was interrupted after initial user creation, and the attacker could not continue with persistence or privilege escalation.



\## Security Outcome



The environment successfully demonstrated:



\- near real-time detection

\- automatic containment

\- prevention of IAM persistence

\- reduction of attacker dwell time



\## Conclusion



The attack simulation validated that CloudTrail, EventBridge, and Lambda can be combined effectively to detect and remediate unauthorized IAM activity.

