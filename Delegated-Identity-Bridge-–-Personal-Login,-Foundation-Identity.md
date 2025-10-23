🧩 Product Requirements Document (PRD)

Title: Delegated Identity Bridge – Personal Login, Foundation Identity

Prepared for: The Agentics Foundation
Date: {{current_date}}
Version: 1.0 Draft


---

1. 🎯 Overview

The Agentics Foundation engages volunteers and collaborators who prefer using their personal Gmail or Outlook accounts.
To maintain professional consistency and security, the foundation needs these users to appear under the @agentics.org identity in shared platforms such as Google Workspace, Disco, and Discord.

This system enables users to log in with personal credentials while being recognized as @agentics.org members through a delegated Single Sign-On (SSO) bridge.


---

2. 🧠 Problem Statement

Volunteers dislike managing multiple Google accounts.

Communication and collaboration appear inconsistent (personal vs. official email).

Admins lack centralized access control and visibility.


Goal: Simplify access for volunteers while preserving the unified Agentics brand and audit control.


---

3. 🎯 Objectives

Objective	Metric

Simplify onboarding	Volunteer access set up in < 30 minutes
Maintain brand identity	100% visible users appear as @agentics.org
Centralize access control	One dashboard to grant/revoke tool access



---

4. 🏗️ Solution Summary

Delegated SSO with Federated Identity Mapping

Personal Gmail / Outlook login
        ↓
Identity Provider (Auth0, WorkOS, or Okta)
        ↓
Federated Mapping:
   jane@gmail.com → jane@agentics.org
        ↓
Google Workspace / Disco / Discord

Volunteers authenticate with their personal email; the identity provider issues a secure token representing them as a @agentics.org identity across connected tools.


---

5. 🔑 Core Features

Feature	Description

Federated Branding	Users always appear as @agentics.org regardless of personal login.
Identity Mapping	Personal → official mapping stored in a secure admin database.
Unified SSO	One-click access to Google Workspace, Disco, and Discord.
Lifecycle Control	Admins can suspend or revoke users centrally.
Audit Logging	Track sign-ins and permission changes for compliance.



---

6. 🧰 Technical Requirements

Category	Requirement

Identity Provider	Auth0 or WorkOS nonprofit plan (OAuth2, SAML2, SCIM support).
Mapping Store	Google Sheet or Supabase database with sync automation.
Connected Apps	Google Workspace, Disco, Discord.
Security	MFA required; session expiry < 12h; audit trail retention 12 months.



---

7. 🧩 Implementation Plan

Phase	Deliverable	Timeline

1. Proof of Concept	IdP setup for 3–5 volunteers	3 weeks
2. Pilot	Connect Disco and Discord	5 weeks
3. Rollout	Add Google Workspace + onboarding automation	8 weeks
4. Review	Collect feedback, finalize access policy	10 weeks



---

8. 💰 Budget Estimate

Item	Annual Cost (CAD)

Identity Provider (nonprofit tier)	$300–$800
Setup and support	$500
Total Estimate	≈ $1,300 CAD



---

9. ⚖️ Risks & Mitigations

Risk	Mitigation

Login confusion	Simple onboarding guide and FAQ
Vendor dependency	Use open standards (SAML, OAuth2)
Admin turnover	Document process in Disco “Ops Handbook”



---

10. 📈 Expected Outcomes

Streamlined onboarding – Volunteers access tools seamlessly.

Unified presence – All users appear as @agentics.org.

Centralized control – Admins manage access securely and quickly.

Improved professionalism – Consistent identity builds trust with partners and funders.



---

