# AWS IAM Attack Detection & Auto Remediation Lab

## Overview

This project demonstrates an end-to-end AWS security workflow for detecting and automatically remediating malicious IAM activity.

The lab simulates an attack scenario where an attacker gains access to an EC2 instance role and attempts to create a malicious IAM user for persistence. The activity is captured by CloudTrail, matched by EventBridge rules, and remediated automatically by a Lambda function.

## Architecture

CloudTrail → EventBridge → Lambda → IAM Cleanup

## Modules Covered

- IAM privilege escalation via EC2 instance role
- CloudTrail-based IAM activity monitoring
- EventBridge rules for IAM threat detection
- Lambda-based automatic remediation
- End-to-end attack simulation and validation

## Attack Scenario

The attack was simulated from an EC2 instance with an attached high-privilege role.

Tested IAM actions included:

- `CreateUser`
- `CreateAccessKey`
- `AttachUserPolicy`

## Observed Behavior

- IAM user creation initially succeeded
- The malicious user was automatically deleted within seconds
- Access key creation failed because the user no longer existed
- Policy attachment failed because the user no longer existed

## Key Findings

- Detection worked in near real-time
- Remediation occurred before attacker persistence
- EventBridge and Lambda provided effective security automation
- IAM user lifecycle could be automatically controlled after detection

## Skills Demonstrated

- AWS IAM security
- CloudTrail monitoring
- Event-driven detection with EventBridge
- Lambda-based remediation
- Attack simulation and validation

## Current Scope

This repository contains notes, findings, and basic supporting artifacts for the lab.

## Planned Improvements

- Expand detection coverage for additional IAM actions
- Add alerting via SNS/email
- Add centralized dashboards or visualization
- Refine Lambda logic and detection filtering
