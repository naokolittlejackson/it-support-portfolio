# INC0012871 — Critical Desktop Power Failure

## Incident Overview

| Field | Details |
|---|---|
| Incident ID | INC0012871 |
| Priority | Critical |
| Status | Resolved |
| Department | Customer Support |
| Category | Hardware and Endpoint Support |
| Subcategory | Desktop Power Failure |
| Environment | Simulated Enterprise Service Desk |
| Simulation Score | +34 |

## Problem Description

A Customer Support employee reported that their
desktop workstation was completely unresponsive.

Pressing the power button produced no indicator
lights, fan activity, or audible beep codes.

The employee was unable to access the systems
required to perform customer support duties.

## Business Impact

The affected employee was unable to handle incoming
customer calls.

Calls were accumulating in the support queue,
potentially increasing customer wait times and
reducing departmental productivity.

The incident was classified as critical because
the hardware failure directly affected customer-facing
business operations.

## Initial Troubleshooting

The employee had already performed the following:

- Attempted to power on the workstation multiple times.
- Tested the wall outlet using another device.
- Confirmed the absence of lights, fan activity,
  and audible beep codes.

## Root Cause Analysis

The workstation remained unresponsive after testing
with a known-good electrical outlet and an alternative
power cable.

These troubleshooting steps ruled out the tested
external power sources as the cause of the issue.

An internal hardware or power delivery failure
was suspected.

Potential causes included:

- Failed power supply unit (PSU).
- Motherboard failure.
- Internal power connection failure.
- Defective power button or circuitry.

The exact failed component was not confirmed.

Given the critical business impact, replacing the
workstation was prioritized over component-level
repair.

## Tools Used

- Service Desk Ticketing System
- Company Chat
- Computer Deployment
- Server Imaging
- PC Shelf Inventory
- Ship Manager
- Hardware and Asset Documentation

## Troubleshooting and Resolution

### Step 1: Confirm Hardware Failure

Contacted the employee through Company Chat.

Requested testing with a known-good electrical
outlet and an alternative power cable.

Confirmed that the workstation remained completely
unresponsive.

### Step 2: Identify Replacement Requirements

Confirmed whether the affected workstation was
a desktop or laptop.

Selected a desktop replacement to match the
employee's existing workstation type.

### Step 3: Determine the Deployment Method

Consulted the organization's hardware and asset
documentation.

Identified Server Imaging as the required deployment
method for Customer Support workstations.

Cloud Provisioning was not selected because it did
not match the department's documented requirements.

### Step 4: Deploy the Replacement Workstation

Opened the Computer Deployment tool.

Built a replacement desktop using Server Imaging.

The completed workstation was added to the
available PC Shelf inventory.

### Step 5: Confirm Delivery Location

Contacted the employee to obtain the site's
receiving dock address.

Confirmed that the replacement needed to be
delivered to the workplace rather than a
residential address.

### Step 6: Arrange Priority Shipment

Opened Ship Manager and configured the shipment:

- Recipient: Affected employee.
- Destination: Site receiving dock.
- Asset: Newly deployed desktop workstation.
- Shipping method: Rush Priority (Instant).
- Prepaid return label: Included.

Selected expedited shipping to minimize operational
downtime.

### Step 7: Coordinate Hardware Return

Instructed the employee to return the defective
workstation using the prepaid return label.

This supported asset recovery and further hardware
assessment.

## Resolution Status

The simulator marked the incident as resolved
and awarded 34 points.

In a production environment, additional validation
would include:

- Confirming receipt of the replacement workstation.
- Verifying successful startup and authentication.
- Confirming network connectivity.
- Testing required Customer Support applications.
- Confirming the employee can resume handling calls.
- Updating asset inventory records.
- Tracking the return of the defective workstation.

## Why This Solution Works

Testing a known-good outlet and replacement power
cable helps isolate external electrical problems
before replacing hardware.

Deploying a replacement workstation minimizes
downtime when immediate component-level repair
is impractical.

Server Imaging provides a standardized workstation
configuration aligned with departmental requirements.

Expedited shipping reduces the duration of the
service interruption.

Including a prepaid return label supports hardware
recovery, inventory management, and further diagnosis.

## Security Considerations

- Use approved operating system images.
- Follow organizational endpoint deployment policies.
- Confirm authorized recipients and delivery locations.
- Maintain accurate hardware inventory records.
- Protect organizational data on defective devices.
- Follow approved data sanitization and disposal
  procedures when applicable.

## Preventive Recommendations

- Maintain an inventory of ready-to-deploy workstations.
- Establish standardized departmental system images.
- Document emergency hardware replacement procedures.
- Monitor hardware age and reliability.
- Maintain accurate asset tracking records.
- Establish business continuity procedures for
  customer-facing departments.

## Key Takeaways

- Hardware failure isolation
- Desktop troubleshooting
- Endpoint provisioning
- Operating system imaging
- Critical incident management
- IT asset lifecycle management
- Business continuity
- Technical documentation
- End-user communication

## Skills Demonstrated

Hardware Troubleshooting | Endpoint Deployment |
Server Imaging | IT Asset Management |
Critical Incident Resolution | Business Continuity
