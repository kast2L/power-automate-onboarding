# Automating HR Onboarding with Power Automate

When a new employee joins the organization, several things need to happen fast — the supervisor needs onboarding instructions, finance needs compensation details, and the employee needs a welcome message with everything they need for day one. Doing this manually means delays, missed steps, and inconsistent communication.

These Power Automate cloud flows solve that by triggering automatically when HR creates a record in SharePoint, then handling all the routing and notifications without anyone having to remember who gets what.

## New Hire Email Notifications

![New Hire Email Notifications Flow](screenshots/01-new-hire-email-notifications-flow.png)

This is the main flow. When a new hire record hits the list, it fires off three emails:

**Supervisor Email** — Goes to the hiring manager and onboarding ambassador. Includes a checklist: register the employee for orientation, set up their workspace, create a first-week agenda, and request system access. Links to onboarding resources are embedded so nobody has to go hunting.

**Welcome Email** — Goes directly to the new employee. Covers orientation registration, Workday tasks they need to complete (benefits enrollment, payroll info, emergency contacts, required training), and introduces their People Operations contacts. The goal is to answer every "what do I do now?" question before they ask it.

**Finance Email** — Goes to the department's finance group with compensation details, FTE, and the recruitment reference number.

The interesting part is the routing — a department lookup table drives who gets what. SharePoint security groups are resolved at runtime so the flow doesn't need hardcoded email lists. If a department's finance partner changes, you update one row in the lookup table and the flow picks it up automatically.

Error handling sends a high-importance Outlook email with a direct link to the failed run, so issues don't go unnoticed.

## Employee Change — Set Permissions

![Employee Change Set Permissions Flow](screenshots/02-employee-change-set-permissions-flow.png)

When an employee change request comes in (promotion, transfer, salary adjustment), the right people need access to review it. This flow provisions SharePoint security group permissions automatically based on the department.

It resolves four permission groups in parallel — COO, Director, Finance, and Staff — and assigns contributor access. The parallel branching keeps it fast even when group lookups take a moment.

## Additional Pay — Set Permissions

![Additional Pay Set Permissions Flow](screenshots/03-additional-pay-set-permissions-flow.png)

Same permission pattern for additional pay requests — bonuses, stipends, supplements, moving expenses. Routes to the correct approval-tier security groups based on department code.

Both permission flows follow the same architecture: trigger on item creation, look up the department, resolve the relevant security groups, assign permissions, and email on failure.
