# iam-attack-scenarios.md
# 🚨 IAM Attack Scenarios & Privilege Escalation Analysis

## 🎯 Objective

Analyze potential IAM-based attack paths in Google Cloud Platform and demonstrate mitigation strategies.

This document simulates realistic enterprise IAM compromise scenarios.

---

# Scenario 1: Service Account Impersonation

## 🧨 Risk

If a user has:
- roles/iam.serviceAccountUser
- Access to a high-privilege service account

They can:
- Impersonate the service account
- Execute actions with elevated privileges

## 🔥 Attack Path

User → Impersonates Service Account → Accesses Compute / Storage → Data Exfiltration

## 🛡️ Mitigation

- Restrict serviceAccountUser role assignment
- Remove high-privilege roles from service accounts
- Use Workload Identity instead of keys
- Monitor serviceAccount impersonation logs

---

# Scenario 2: Privilege Escalation via Role Admin

## 🧨 Risk

User has:
- roles/iam.roleAdmin
- roles/iam.serviceAccountUser

Potential Impact:
- Modify custom roles
- Grant self elevated permissions
- Escalate privileges indirectly

## 🛡️ Mitigation

- Separate IAM role management from service account usage
- Limit roleAdmin to security administrators only
- Enable audit logging for SetIamPolicy

---

# Scenario 3: Excessive Editor Role Usage

## 🧨 Risk

Editor role allows:
- Resource modification
- Service account manipulation
- Storage changes

Impact:
- Lateral movement
- Data tampering
- Infrastructure sabotage

## 🛡️ Mitigation

- Replace Editor with custom least-privilege roles
- Bind permissions at resource level
- Review inherited permissions regularly

---

# Scenario 4: Service Account Key Leakage

## 🧨 Risk

If JSON key is exposed:
- Attacker gains long-term credential
- Hard to detect immediately

## 🛡️ Mitigation

- Disable service account key creation
- Rotate keys regularly
- Use Workload Identity
- Monitor iam.serviceAccountKeys.create logs

---

# Scenario 5: Policy Inheritance Misconfiguration

## 🧨 Risk

Permissions granted at:
- Organization level
- Folder level

May unintentionally grant broad access to projects.

## 🛡️ Mitigation

- Review policy inheritance
- Use resource-level IAM bindings
- Apply org constraints for guardrails

---

# 🔎 Detection Strategy

Monitor logs for:

protoPayload.methodName="SetIamPolicy"
protoPayload.methodName="CreateServiceAccountKey"
protoPayload.methodName="AddIamPolicyBinding"

---

# 🧠 Key Takeaways

- IAM is the primary attack surface in cloud environments.
- Privilege escalation often occurs through role overlap.
- Service accounts are high-value targets.
- Guardrails must exist at the organization level.
- Continuous monitoring is mandatory for secure cloud operations.
