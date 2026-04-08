# I Automated Our Entire HR Onboarding Email Process With Power Automate. Here's How.

We were sending hundreds of manual onboarding emails a year across 7 departments. Now we send zero.

HR would create the new hire record. Then someone would manually email the supervisor with onboarding instructions. Someone else would email finance with comp details. And somewhere along the way, the new employee would get a welcome message — sometimes on time, sometimes not, sometimes missing half the information they needed.

Multiply that across hundreds of hires a year, and you've got a system held together by memory and good intentions.

So I built three Power Automate cloud flows to handle it. No more forgotten emails. No more inconsistent messaging. No more "wait, did anyone tell finance?"

Here's what I built and the design decisions behind it.

---

## The Main Flow: New Hire Email Notifications

![New Hire Email Notifications Flow](screenshots/01-new-hire-email-notifications-flow.png)

This is the one that replaced the most manual work.

The trigger is simple — when HR creates a new hire record in SharePoint, the flow fires. From there, it sends three separate emails to three different audiences, each with different content.

**The Supervisor Email** goes to the hiring manager and the onboarding ambassador.

It's not just a heads-up — it's a full action checklist. Register the employee for orientation. Set up their workspace. Build a first-week agenda. Request system access. Every link they need is embedded in the email so nobody has to dig through SharePoint looking for the right onboarding page.

**The Welcome Email** goes directly to the new employee.

This one matters because day-one anxiety is real. It covers orientation registration, walks them through what they need to do in Workday (benefits, payroll, emergency contacts, required training), tells them about the welcome bag, and introduces their People Operations contacts by name.

The goal: answer every "what do I do now?" question before they think to ask it.

**The Finance Email** goes to the department's finance group with comp details, FTE, and the recruitment reference number. Straightforward, but critical for the people who need to set up funding.

### The Design Decision That Made It Maintainable

Here's the part I'm most proud of: **none of the recipient routing is hardcoded.**

A department lookup table in SharePoint drives everything. The flow reads the new hire's department code, looks it up, and resolves the correct finance partner, HR contacts, and SharePoint security groups at runtime.

Why does this matter? Because people change roles constantly in HR. When a department's finance partner changes, someone updates one row in the lookup table. That's it. The flow picks it up on the next run. No one touches the flow definition.

I also built the email bodies using separate Compose actions for each section — the HTML, the recipients, the CC list. It keeps the flow readable and makes it easy to update one piece without breaking another.

### Error Handling That Actually Works

If the flow fails, it sends a high-importance Outlook email with:

- Which new hire record failed
- The timestamp
- A direct link to the failed flow run

No one has to go hunting through run history wondering if something went wrong. If it breaks, you know immediately.

---

## The Permission Flows: Employee Change & Additional Pay

These two flows solve a different but related problem.

When someone submits an employee change request (promotion, transfer, salary adjustment) or an additional pay request (bonus, stipend, moving expenses), the right approvers need access to the SharePoint item. Without automation, an admin would manually add people to the right security groups every time.

### Employee Change Permissions

![Employee Change Set Permissions Flow](screenshots/02-employee-change-set-permissions-flow.png)

Triggers on item creation. Looks up the department. Resolves four permission groups in parallel — COO, Director, Finance, and Staff — and assigns contributor access.

The parallel branching was a deliberate choice. Each group lookup hits SharePoint independently, so they run concurrently instead of waiting on each other. Faster execution, and if one group fails, it doesn't block the others.

Both permission flows also break role inheritance and explicitly add the record creator back with Contribute access — so the person who submitted the request never loses visibility into their own item.

### Additional Pay Permissions

![Additional Pay Set Permissions Flow](screenshots/03-additional-pay-set-permissions-flow.png)

Same architecture, different trigger list. Routes to approval-tier security groups based on department code.

Both flows share the same pattern: trigger on creation, department lookup, parallel group resolution, creator permission grant, and email on failure. Once you build one, the second is mostly configuration.

---

## What I'd Tell Someone Building Something Similar

1. **Start with the lookup table pattern.** If your routing logic depends on organizational structure, put it in a SharePoint list, not in the flow. You'll thank yourself in six months when someone changes roles and you don't have to republish anything.

2. **Use Compose actions to build your email HTML.** It's tempting to put everything inline in the "Create item" or "Send email" action. Don't. Break it into pieces. Your future self reading the flow will appreciate it.

3. **Parallel branches are your friend for independent lookups.** If two things don't depend on each other, don't run them sequentially. Power Automate handles parallel execution well and it makes a real difference when you're resolving multiple security groups.

4. **Always build error handling that notifies someone.** A flow that fails silently is worse than no automation at all. An Outlook email with a link to the failed run takes five minutes to set up and saves hours of detective work.

5. **Break inheritance carefully.** If you're using `breakroleinheritance(copyRoleAssignments=false)`, remember to add the record creator back explicitly. Otherwise the person who submitted the request loses access to their own item.
