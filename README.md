# Power Automate HR Onboarding Flows

Cloud flows built on Microsoft Power Platform for automating HR onboarding email notifications and permission provisioning. These flows trigger on SharePoint list events and orchestrate multi-recipient email notifications, department-based routing, and security group management.

## Architecture

### 1. New Hire Email Notifications

![New Hire Email Notifications Flow](screenshots/01-new-hire-email-notifications-flow.png)

**Trigger:** SharePoint — When a new hire record is created

Sends three email notifications when a new employee is onboarded:

- **Supervisor Email** — Notifies the supervisor and onboarding ambassador with action items: register the employee for orientation, prepare for day one (space, phone, systems access, first-week agenda), and links to onboarding resources.
- **Welcome Email** — Sent to the new employee with onboarding registration info, Workday task checklist (benefits, payroll, emergency contacts, retirement, training), welcome bag instructions, and People Operations partner contacts.
- **Finance Email** — Notifies the department's finance group with compensation details, FTE, and recruitment reference number.

**Key design patterns:**
- Department lookup drives dynamic recipient routing (finance groups, HR partners)
- SharePoint security groups (HRBucket3/4) resolved at runtime for distribution
- Compose actions build HTML email bodies with dynamic field references
- Separate Compose actions for mailto link generation (avoids nested expression/HTML quoting)
- Error handling sends a high-importance Outlook email on scope failure with a direct link to the flow run history

### 2. Employee Change — Set Permissions

![Employee Change Set Permissions Flow](screenshots/02-employee-change-set-permissions-flow.png)

**Trigger:** SharePoint — When an item is created

Provisions SharePoint security group permissions when an employee change request is submitted. Routes to the correct permission groups based on the request type and department:

- Resolves department-specific security groups (COO, Director, Finance, Staff)
- Assigns contributor-level permissions per group
- Handles multiple permission scopes in parallel branches
- Error handling with email notification on failure

### 3. Additional Pay — Set Permissions

![Additional Pay Set Permissions Flow](screenshots/03-additional-pay-set-permissions-flow.png)

**Trigger:** SharePoint — When an item is created

Similar permission provisioning pattern for additional pay requests (bonuses, stipends, supplements). Routes to approval-tier security groups based on department code:

- Parallel resolution of COO, Director, Finance, and Staff permission groups
- Contributor-level SharePoint group assignment
- Department-based routing via lookup table
- Error handling with email notification on failure

## Flow Definition

The `flow-definition.json` contains the full Logic Apps workflow definition for the New Hire Email Notifications flow. This is the `clientdata` payload stored in the Dataverse `workflows` entity, deployable via the Dataverse Web API:

```http
PATCH /api/data/v9.2/workflows({flow-id})
Content-Type: application/json

{
  "clientdata": "<contents of flow-definition.json>"
}
```

## Technology Stack

- **Microsoft Power Automate** — Cloud flow orchestration
- **SharePoint Online** — Trigger source, data storage, security group management
- **Office 365 Outlook** — Error notification emails
- **Dataverse Web API** — Programmatic flow deployment and updates

## Deployment Notes

- Flow definitions are managed as JSON and deployed via the Dataverse Web API (`PATCH workflows.clientdata`)
- Connection references must be configured per environment (SharePoint, Outlook)
- Flows must be in the OFF state to update `clientdata`; re-enable after deployment
- SharePoint security groups and department lookup lists must be pre-provisioned
