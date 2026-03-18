# Attack Simulation

## Objective

This phase validates whether the detection and remediation pipeline can stop IAM persistence attempts after a privilege escalation scenario.

## Attack Context

The attack was simulated from an EC2 instance with an attached IAM role that had elevated privileges.

The following identity was verified from the instance:

- Assumed role: `ec2-admin-role`

Command used:

```bash
aws sts get-caller-identity

Simulated Actions
1. Malicious IAM User Creation

Command:

aws iam create-user --user-name evil-user

Observed result:

The IAM user was created successfully at first

2. Validation Check

Command:

aws iam get-user --user-name evil-user

Observed result:

The user no longer existed

This indicated that the remediation function had already deleted it

3. Access Key Persistence Attempt

Command:

aws iam create-access-key --user-name evil-user

Observed result:

Failed with NoSuchEntity

The user had already been removed before persistence could be established

4. Privilege Escalation via Policy Attachment

Command:

aws iam attach-user-policy \
  --user-name evil-user \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

Observed result:

Failed with NoSuchEntity

The user did not exist anymore

Conclusion

The attack simulation showed that:

malicious IAM user creation could be detected

remediation was triggered quickly

persistence attempts failed because the user was removed

the attacker could not continue with access key creation or policy attachment