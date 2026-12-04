
# INC0012861 — Legal Name Change and Account Update

## Incident Overview

| Field | Details |
|---|---|
| Ticket ID | INC0012861 |
| Priority | Low |
| Status | Resolved |
| Department | Finance |
| Category | Identity and Access Management |
| Subcategory | User Account Administration |
| Request Type | Service Request |
| Environment | Simulated Enterprise Service Desk |
| Simulation Score | +18 |

## Problem Description

A Finance employee requested an update to their
enterprise account following a legal name change
after marriage.

The employee requested the following modifications:

- Update the account display name.
- Update the primary email address.
- Retain the previous email address as an alias.

The request stated that Human Resources had already
approved the legal name change and updated the
employee's records.

## Business Impact

Updating the employee's identity ensures consistency
between HR records and enterprise directory services.

Retaining the previous email address as an alias
maintains communication continuity and reduces the
risk of missed business correspondence.

The request was classified as low priority because
the employee did not report an interruption to
existing account access.

## Technical Analysis

The employee's directory profile contained outdated
identity information following a legal name change.

Updating the primary email address alone would not
automatically preserve the previous email address
in the simulated environment.

The previous address therefore needed to be manually
configured as an email alias.

## Tools Used

- Enterprise Directory Management
- User Profile Management
- Identity Configuration
- Email Alias Management
- Service Desk Ticketing System

## Troubleshooting and Resolution

### Step 1: Review the Service Request

Reviewed the requested identity changes and the
reported HR approval.

### Step 2: Locate the User Account

Navigated to the Directory Management tool and
searched for the employee's existing account.

Opened the Profile tab.

### Step 3: Update Identity Information

Selected the Edit Identity option and updated the
employee's display name to reflect the new legal name.

### Step 4: Update the Primary Email Address

Configured the new primary email address according
to the requested naming convention.

### Step 5: Configure an Email Alias

Manually added the employee's previous email address
as an alias.

This step was necessary because the simulated
directory did not automatically retain the old
email address.

### Step 6: Save Configuration Changes

Saved the updated identity and email configuration.

## Resolution Status

The simulator marked the request as resolved and
awarded 18 points.

In a production environment, additional validation
would include:

- Confirming the updated display name.
- Verifying the new primary email address.
- Testing email delivery to both addresses.
- Confirming continued account access.
- Checking directory synchronization, if applicable.

## Why This Solution Works

Updating the display name ensures that the employee's
directory identity reflects their legal name.

Changing the primary email address establishes the
employee's updated professional email identity.

Retaining the previous address as an alias allows
messages sent to the former address to continue
reaching the employee's mailbox.

This supports business continuity without requiring
a separate user account.

## Security Considerations

- Confirm authorization before modifying identities.
- Follow established HR and IT approval procedures.
- Avoid creating unnecessary duplicate accounts.
- Check for conflicting email addresses.
- Preserve existing access permissions unless
  additional changes are authorized.
- Document identity modifications for auditing.

## Preventive Recommendations

- Establish standardized legal name change procedures.
- Coordinate identity updates between HR and IT.
- Include email alias retention in account update
  checklists.
- Validate email delivery following identity changes.

## Key Takeaways

- Enterprise user account administration
- Identity lifecycle management
- Primary email address configuration
- Email alias management
- HR and IT coordination
- Business continuity
- Change documentation

## Skills Demonstrated

Identity and Access Management | Directory Services |
User Account Administration | Email Configuration |
Service Request Fulfillment | Technical Documentation
