---
title: Identity security in Microsoft Defender overview - Identity security in Microsoft Defender | Microsoft Learn
description: Learn how identity security in Microsoft Defender helps detect, investigate, and respond to identity-based attacks in on-premises, cloud, and hybrid environments.
canonicalUrl: https://learn.microsoft.com/en-us/defender-for-identity/what-is
platformId: e873ac6a-38a1-8a31-cd37-5571c7bfa2c0
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
feedback_system: Standard
feedback_product_url: https://aka.ms/MDIcommunity
breadcrumb_path: /azure-advanced-threat-protection/bread/toc.json
author: martin77s
ms.author: maschvar
ms.collection: M365-security-compliance
ms.service: microsoft-defender-for-identity
ms.suite: ems
ms.date: 2026-07-23T00:00:00Z
ms.topic: overview
ai-usage: ai-assisted
ms.reviewer: AbbyMSFT
document_id: 81189541-c7e6-43b6-9766-63da782702e2
document_version_independent_id: 81189541-c7e6-43b6-9766-63da782702e2
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-identity/what-is.md
site_name: Docs
depot_name: Learn.ATP-Docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: what-is
moniker_range_name: ''
source_path: defender-for-identity/what-is.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-identity/what-is.md
---

# Identity security in Microsoft Defender overview - Identity security in Microsoft Defender

Microsoft Defender helps organizations detect, investigate, and respond to identity-based attacks in on-premises, cloud, and hybrid environments. Attackers frequently target identities such as users, applications, and service accounts to gain access, escalate privileges, and maintain persistence.

Defender monitors identity signals from on-premises Active Directory, Microsoft Entra ID, and other IAM solutions (for example, Okta). It analyzes these signals using behavioral analytics, threat intelligence, and known attack patterns to detect suspicious activity throughout the identity attack lifecycle. Alerts include investigation context in the Microsoft Defender portal, helping security teams understand what happened, why it matters, and how to respond.

## Identity Security

Microsoft Defender provides identity security capabilities as part of Microsoft Identity Security. Identity Security focuses on protecting identities by providing visibility into identity coverage and posture, detecting identity‑based threats, and enabling investigation and response for identity systems, applications, and infrastructure.

Defender correlates identity signals with data from endpoints, email, SaaS applications, cloud workloads, and other security sources in the Microsoft Defender portal. This correlation helps security teams identify anomalous behavior, track attacker movement, and respond through unified incidents that reflect the full scope of an attack rather than isolated alerts.

## Identity security capabilities

Defender delivers a modern identity threat detection solution with:

- Proactive identity security posture assessments
- Real‑time threat detection using analytics and behavioral intelligence
- Investigation of suspicious activities with clear, actionable incident context
- Remediation actions for compromised identities

### Prevent breaches with proactive identity security posture assessments

Defender helps organizations proactively reduce their identity attack surface. It evaluates identity configurations and highlights security weaknesses that attackers commonly exploit, allowing teams to address risks before they are abused.

Key posture capabilities include:

- Identity security posture assessments available through Microsoft Secure Score
- Identification of risky configurations and exposures
- Analysis of lateral movement paths that reveal how an attacker could traverse the environment

These insights help organizations strengthen identity resilience and reduce the likelihood of successful compromise.

### Detect identity-based threats

Defender is designed to detect threats that specifically target identities, including both human and non-human identities such as service accounts, synchronization accounts, and applications. Detection is based on behavioral analytics and signal correlation rather than single events.

Defender monitors and analyzes identity activity such as:

- Authentication and authorization behavior
- Credential abuse and risky sign ins
- Privilege escalation and suspicious role or group membership changes
- Lateral movement attempts within the environment
- Abnormal behavior related to service accounts and other non‑human identities

The following table shows how identity security detections align to key stages of an identity-based attack:

| Attack stage | Identity security detections |
| --- | --- |
| Reconnaissance | Identifies suspicious discovery activity, such as attempts to enumerate user names, group membership, IP addresses, and resources. |
| Compromised credentials | Detects attempts to compromise credentials using techniques such as brute force, repeated failed authentications, and suspicious changes to user group membership. |
| Lateral movement | Detects attempts to move laterally and expand control of sensitive identities and across different environments. |
| AD Domain dominance | Highlights behavior associated with full domain compromise, such as remote code execution on domain controllers, DCShadow, malicious domain controller replication, and Golden Ticket activity. |

Attackers often begin with any accessible identity and then move laterally toward high-value targets such as domain administrators, global administrators, and application administrators, along with sensitive data. Defender helps identify these behaviors early by building behavioral profiles for users, devices, and accounts and detecting deviations that indicate attacker activity.

### Investigate identity threats

Defender generates alerts that are enriched with context such as affected identities, related activity, and attacker techniques. Analysts can use this context to validate suspicious behavior and understand what happened.

Defender also supports identity investigation and hunting workflows. Identity entities and authentication activity are available within the Microsoft Defender portal, enabling security teams to investigate activity patterns and hunt for additional identity-based threats affecting cloud, on-premises, and hybrid users.

### Respond to identity-based attacks

Defender for Identity supports response by:

- Correlating identity alerts into unified incidents in Microsoft Defender
- Providing identity context (users, accounts, roles, and lateral movement indicators) to scope impact and prioritize actions
- Enabling remediation actions in the Microsoft Defender portal for affected identities and related entities

## Microsoft Defender portal experience

The Microsoft Defender portal provides a unified experience for monitoring, investigating, and responding to identity threats. From the portal, security teams can:

- View identity based alerts and correlated incidents
- Investigate users, devices, and identity relationships
- Track identity security posture and remediation recommendations
- Perform response actions on compromised identities

By contributing rich identity context into unified incidents, Defender helps security teams understand attacker behavior, prioritize risk, and take action to disrupt identity-based attacks throughout the organization.

## Architecture overview

Microsoft Defender for Identity uses lightweight [sensors](deploy/deploy-defender-identity), API connectors, and a cloud‑based analytics service managed in the Microsoft Defender portal.

Sensors run on your identity infrastructure, capturing and parsing relevant network traffic and Windows events locally. API connectors integrate external Identity and Access Management (IAM) systems, to provide comprehensive identity protection.

Only the required signals are sent to the Defender for Identity cloud service, minimizing performance impact and avoiding complex network changes.

The cloud service analyzes identity signals and integrates them with other Microsoft Defender workloads, contributing identity intelligence to correlated alerts and incidents in Microsoft Defender.