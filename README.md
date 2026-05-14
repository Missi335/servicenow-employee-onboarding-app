# ServiceNow Employee Onboarding App

## Overview

This project is a custom ServiceNow Employee Onboarding App built as part of my ServiceNow System Administrator learning.

The app manages employee onboarding requests and uses Flow Designer to automate manager approval, request status updates, and task creation for support teams.

## Business Problem

Employee onboarding often involves different teams such as IT, HR, and workplace support. Without a clear process, tasks can be missed, delayed, or tracked manually.

This app creates a simple onboarding process where a new employee request is submitted, approved by a manager, and converted into fulfilment tasks.

## Solution Built

I created a custom ServiceNow application called Employee Onboarding.

The app includes:

- Custom Employee Onboarding Request table
- Custom form layout
- Choice fields for Department, Approval Status, and Request Status
- Manager approval using Flow Designer
- Automated request status updates
- Automated task creation for onboarding activities
- End-to-end testing with a sample onboarding request

## ServiceNow Features Used

- ServiceNow Studio
- Custom application scope
- Custom table
- Fields and choice values
- Form layout configuration
- Reference field to User table
- Flow Designer
- Record Created trigger
- Update Record action
- Ask for Approval action
- If condition
- Create Record action
- Task table
- Approval testing

## Table Created

Table label:

Employee Onboarding Request

Key fields:

- Employee Name
- Department
- Job Title
- Start Date
- Manager
- Laptop Required
- Email Account Required
- Software Access Required
- Phone Required
- Security Badge Required
- Approval Status
- Request Status
- Additional Notes

## Flow Designer Logic

The flow starts when a new Employee Onboarding Request is created with Request Status set to New.

Flow steps:

1. Update Request Status to Waiting for Approval.
2. Update Approval Status to Requested.
3. Send approval request to the selected Manager.
4. If approved, update Approval Status to Approved.
5. Update Request Status to In Progress.
6. Create a task for laptop and user access setup.
7. Create a task for HR onboarding checks.
8. Create a task for workplace access and badge preparation.

## Testing

I tested the app using a sample onboarding request.

Test record:

- Employee Name: Sara Ahmed
- Department: IT
- Job Title: Service Desk Analyst
- Approval Status: Requested
- Request Status: New

Test result:

- Flow triggered successfully
- Request moved to Waiting for Approval
- Manager approval was generated
- Approval was completed
- Request moved to In Progress
- Three task records were created successfully

Created tasks:

- Set up laptop and user access for employee onboarding
- Complete HR onboarding checks
- Prepare workplace access and badge

## Screenshots

### App opened in Studio

![App opened in Studio](03-app-open-in-studio.png.png)

### Employee Onboarding Request table

![Employee Onboarding Request table](4-employee-onboarding-request-table.png.png)

### Choice values

![Department choice values](5-department-choice-values.png.png)

![Approval and request status choices](6-approval-and-request-status-choices.png.png)

### Form layout

![Employee onboarding form layout](8-employee-onboarding-form-layout.png.png)

### Flow Designer automation

![Flow Designer automation active](10-flow-designer-onboarding-automation-active.png.png)

### Test request waiting for approval

![Test request waiting for approval](11-test-request-waiting-for-approval.png.png)

### Approved request in progress

![Approved request in progress](12-approved-request-in-progress.png.png)

### Created onboarding tasks

![Created onboarding tasks](13-created-onboarding-tasks.png.png)

## What I Learned

This project helped me practise ServiceNow System Administrator skills including custom app creation, table configuration, form layout, choice fields, approvals, Flow Designer, task automation, and testing.

It also helped me understand how ServiceNow can automate a real business process without coding.

## Project Status

Completed
