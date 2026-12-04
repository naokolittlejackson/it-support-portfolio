
# INC0012855 — Expired Password Preventing User Login

## Incident Overview

| Field | Details |
|---|---|
| Incident ID | INC0012855 |
| Priority | High |
| Status | Resolved |
| Department | Engineering |
| Category | Identity and Access Management |
| Subcategory | Password Expiration |
| Environment | Simulated Enterprise Service Desk |
| Simulation Score | +20 |

## Problem Description

An Engineering employee returned from a three-week
vacation and was unable to authenticate to their
workstation.

The login interface indicated that the user's password
had expired. The employee was also unable to update
the password directly from the login screen.

## Business Impact

The affected employee was the lead developer responsible
for a payment processing module.

The authentication issue prevented access to the
development environment, creating a potential risk
to an upcoming Friday sprint deadline.

The incident was classified as high priority due to
its business impact and urgency.

## Root Cause

The user's password had expired during an extended
period of inactivity, and the login interface did not
allow the user to complete the password change.

An administrative password reset was required to
restore access.

## Tools Used

- Enterprise Directory Management
- Authentication Management
- Identity Verification System
- Company Chat
- Service Desk Ticketing System

## Troubleshooting and Resolution

### Step 1: Locate the User Account

Navigated to the Directory Management tool and
located the affected employee's account.

### Step 2: Verify User Identity

Opened the Authentication tab and initiated a
verification code request.

Requested the verification code through the
simulated company's approved communication channel
and completed identity verification.

### Step 3: Reset the Password

After successfully verifying the user's identity,
initiated an administrative password reset.

Generated a temporary password.

### Step 4: Secure Credential Delivery

Delivered the temporary password through Company Chat,
as required by the simulated organization's policy,
rather than through email.

### Step 5: Password Change Instructions

Instructed the employee to change the temporary
password upon first login.

## Resolution Status

The simulator marked the incident as resolved and
awarded 20 points.

In a production environment, I would additionally
confirm that the employee could authenticate, change
their temporary password, and access the required
development resources before closing the incident.

## Why This Solution Works

Password expiration prevents authentication using
an expired credential.

An authorized administrative password reset provides
a temporary credential that allows the user to
regain access.

Identity verification reduces the risk of unauthorized
password resets and account takeover.

Requiring a password change at first login prevents
continued reliance on the temporary credential.

## Security Considerations

- Verify identity before resetting credentials.
- Follow organizational authentication policies.
- Use approved credential delivery mechanisms.
- Never include passwords in ticket documentation.
- Require temporary password changes when applicable.
- Escalate suspicious password reset requests.

## Preventive Recommendations

- Implement password expiration notifications if
  expiration is required by organizational policy.
- Provide secure self-service password reset options.
- Educate employees on account recovery procedures.
- Review password policies against current security
  guidance.

## Key Takeaways

- Identity and access management fundamentals
- Secure password reset procedures
- User identity verification
- Social engineering risk mitigation
- Incident prioritization
- Business impact assessment
- Professional technical documentation

## Skills Demonstrated

Identity and Access Management | Authentication |
Password Management | Incident Resolution |
Information Security | Technical Support
