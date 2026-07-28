# HR Onboarding Flows — CLAUDE.md

## What This Is
Power Automate flow definitions (JSON exports) for the OKEDHR SharePoint site HR workflows. These are reference copies — the live flows run in the KE Dev RTD Power Platform environment.

## SharePoint Context
- **Site**: `https://arizonastateu.sharepoint.com/sites/OKEDHR`
- **Connection**: `shared_sharepointonline-2`
- **HR Staff Group**: `OKED HR Members` (ID: 5) — NOT `DL.HR.Staff` or `DL.ORG.OKED.HR.Staff`

## Known API Rules
- `EnsureUser` → always **POST**, never GET (405 if wrong)
- `breakroleinheritance` → returns "Item does not exist" when caller lacks item-level permission (not actually missing)
- `sitegroups/getbyname()` → case-sensitive, must match exact SharePoint group title
- Department-specific groups (AVP/COO, Director, Finance) are dynamically resolved from a department lookup list — not hardcoded

## Flow Patterns
Each Set Permissions flow follows the same structure:
1. Trigger on item created/modified
2. Break role inheritance (remove inherited permissions)
3. Parallel branch: Get group IDs (AVP/COO, Director, Finance, HR Staff) + Get Creator User ID
4. Assign Contribute (roledefid=1073741827) to each principal
5. Error scope: send failure email notification

## Lists Referenced
- Employee Change (list GUID: `1ceefa6e-5485-4518-a66a-a0e9136a4364`)
- New Hire
- Additional Pay
- Department lookup list (provides SP group names per department)

## When Debugging Flow Failures
1. Check if the item ID actually exists and the connection account can see it
2. Verify SharePoint group names haven't changed — query `_api/web/sitegroups?$select=Id,Title`
3. Check HTTP methods: GET for reads, POST for writes (`ensureuser`, `breakroleinheritance`, `addroleassignment`)
