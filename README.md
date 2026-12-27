# Microsoft 365 Admin & Help Desk Lab
 
A hands-on Microsoft 365 administration lab built around a fictional 10-person dental office, **Rockland Dental Group**. I set up the tenant from scratch, created users and groups, worked through real help desk tickets, enforced MFA with Conditional Access, offboarded a departing employee, and set up Microsoft Teams. I documented every step with screenshots.
 
Along the way I ran into several real problems (a portal that wouldn't load, a license that didn't apply, MFA that wasn't being enforced) and troubleshot each one. Those are written up below.
 
---
 
## At a glance
 
| | |
|---|---|
| **Tenant** | `robbenslab.onmicrosoft.com` |
| **License** | Microsoft 365 Business Premium (30-day trial, 25 licenses, recurring billing turned off) |
| **Users** | 10 employees across 4 departments + 1 admin |
| **Portals used** | Microsoft 365 admin center, Microsoft Entra admin center, Exchange admin center, Teams admin center, Outlook on the web, Microsoft Teams |
| **Tickets resolved** | 8 help desk tickets, 3 setup issues, 1 full offboarding, 2 Teams tickets |
 
## Skills shown
 
- **User lifecycle:** onboarding (single and bulk CSV), licensing, offboarding
- **Identity & access:** Conditional Access, MFA enforcement, session revocation, least privilege, sign-in log analysis
- **Exchange Online:** shared mailboxes, mailbox permissions (Full Access, Send As), forwarding, deleted item recovery, message trace
- **Groups:** Microsoft 365 groups vs. distribution lists vs. security groups
- **Microsoft Teams:** team creation, channels, membership, Teams admin center
- **Troubleshooting:** reading error details, checking Service health, ruling out unrelated causes, documenting fixes
 
## Repo contents
 
```
m365-admin-lab/
├── README.md                     ← this file
├── ticket-log.md                 ← every ticket: request, steps, result, time
├── rockland-dental-users.csv     ← bulk user import file
└── screenshots/                  ← all screenshots, named by phase and step
```
 
---
 
## The company
 
| Name | Title | Department |
|---|---|---|
| Maria Lopez | Office Manager | Management |
| Emily Chen | Practice Administrator | Management |
| James Carter | Dentist | Clinical |
| Aisha Khan | Dental Hygienist | Clinical |
| Daniel Kim | Dental Assistant | Clinical |
| Sofia Rossi | Front Desk Coordinator | Front Desk |
| Kevin Brown | Receptionist | Front Desk |
| Tyler Brooks | Front Desk Associate | Front Desk |
| Priya Patel | Billing Specialist | Billing |
| Marcus Green | Insurance Coordinator | Billing |
 
---
 
## Phase 0: Tenant setup
 
Started a Microsoft 365 Business Premium trial and **turned off recurring billing right away**, so the trial ends instead of converting to a paid plan.
 
| Trial active | Recurring billing off | 25 licenses available |
|---|---|---|
| ![](screenshots/00-01-trial-activated.png) | ![](screenshots/00-02-recurring-billing-off.png) | ![](screenshots/00-03-licenses-available.png) |
 
### Issue: Exchange admin center wouldn't load
 
![](screenshots/errors-exchange-admin-center-wont-load.png)
 
> "The Exchange admin center can't load because the Office 365 Exchange Online application … is disabled or unavailable in your organization."
 
**Troubleshooting:**
1. Checked **Microsoft 365 Service health**. Found two Exchange advisories (EX1598977, tenant-to-tenant migrations; EX1591961, Outlook on the web search). **Neither matched the symptom**, so I ruled both out.
2. Confirmed the trial was active and licenses existed.
3. **Cleared the browser cache, signed out, and signed back in.** The Exchange admin center loaded.
 
**Likely cause:** Exchange Online finished setting up in the new tenant, but the browser kept showing a cached error and an old session.
 
---
 
## Phase 1: Users and licensing
 
Created one user by hand and bulk-imported nine more from a CSV file.
 
| Single user | Bulk CSV upload |
|---|---|
| ![](screenshots/01-01-add-user-form.png) | ![](screenshots/01-02-bulk-csv-upload.png) |
 
### Issue: "Something went wrong" in Outlook (unlicensed user)
 
I removed Tyler Brooks's license on purpose to reproduce a common ticket. Outlook on the web showed only "Something went wrong," so I opened **More details**:
 
![](screenshots/01-04-unlicensed-user-error.png)
 
```
err: Microsoft.Exchange.Clients.Owa2.Server.Core.OwaUserHasNoMailboxAndNoLicenseAssignedException
```
 
**Fix:** assigned the Business Premium license. Tyler's mailbox was ready in about 10 minutes.
 
![](screenshots/01-05-tyler-mailbox-working.png)
 
### Issue: license selected during setup but didn't apply
 
After creating Maria Lopez, the user list showed her as **Unlicensed**, even though Business Premium was selected in the wizard.
 
| Before | After |
|---|---|
| ![](screenshots/01-03-user-list-with-licenses.png) | ![](screenshots/01-06-maria-license-fixed.png) |
 
**Fix:** assigned the license manually and confirmed it in the user list.
**Lesson:** always check licenses in the user list after creating accounts. Don't assume the wizard worked.
 
---
 
## Phase 2: Groups and shared mailboxes
 
Created one of each group type to show when each one is used:
 
| Type | Name | Used for |
|---|---|---|
| Microsoft 365 group | Billing Team | Collaboration: shared inbox, calendar, files |
| Distribution list | All Staff | Email only: one address reaches everyone |
| Security group | Clinical-Access | Permissions only: no email address (least privilege) |
 
| Microsoft 365 groups | Distribution list | Security group |
|---|---|---|
| ![](screenshots/02-01a-group-types.png) | ![](screenshots/02-01b-group-types.png) | ![](screenshots/02-01c-group-types.png) |
 
The tenant also contains **system-created groups** (All Company, robbenslab, and a Viva Engage group marked "DO NOT DELETE"). I reviewed them and left them in place.
 
**Shared mailbox:** `frontdesk@` for patient email, with Sofia, Kevin, and Tyler as members. Shared mailboxes don't need a license (under 50 GB).
 
| Members | Opened in Outlook |
|---|---|
| ![](screenshots/02-02-shared-mailbox-members.png) | ![](screenshots/02-03-shared-mailbox-in-outlook.png) |
 
Adding members through the admin center gave them **Full Access and Send As** at the same time. That matters when deciding how much access someone should have.
 
---
 
## Phase 3: Help desk tickets
 
Full details for each ticket are in [`ticket-log.md`](ticket-log.md).
 
### Ticket 1: "I forgot my password" (Sofia Rossi)
Verified the user's identity first, then reset the password with "require change at next sign-in." The temporary password goes to the user by phone or in person, **never by email to the account they're locked out of.**
 
![](screenshots/03-01-password-reset.png)
 
### Ticket 2: "I got a new phone, MFA doesn't work" (Tyler Brooks), the biggest finding
 
I required Tyler to re-register MFA, but **he wasn't prompted at sign-in**. His account also showed **no MFA methods registered at all.**
 
![](screenshots/03-02-mfa-reregister.png)
 
**Root cause:** resetting MFA methods doesn't *enforce* MFA. Nothing in the tenant required it.
 
**Fix:** built a Conditional Access policy:
 
| Setting | Value |
|---|---|
| Name | Require MFA – All users |
| Users | All users, **excluding the admin account** to prevent lockout |
| Resources | All resources |
| Grant | Require multifactor authentication |
| State | Tested in Report-only, then On |
 
Security defaults had to be disabled first, since they can't run at the same time as Conditional Access.
 
| Users | Resources | Grant | Policy on |
|---|---|---|---|
| ![](screenshots/03-02c-ca-policy-users.png) | ![](screenshots/03-02d-ca-policy-resources.png) | ![](screenshots/03-02e-ca-policy-grant.png) | ![](screenshots/03-02f-ca-policy-enabled.png) |
 
**Verified:** Tyler was prompted, registered Microsoft Authenticator, and the sign-in log shows the policy result as **Success**.
 
| MFA prompt | Authenticator registered | Policy applied in sign-in log |
|---|---|---|
| ![](screenshots/03-02g-tyler-mfa-prompt.png) | ![](screenshots/03-02h-tyler-mfa-registered.png) | ![](screenshots/03-02i-signin-log-ca-applied.png) |
 
> In production, only a dedicated break-glass emergency account would be excluded, and the policy would be tested in Report-only before security defaults were turned off, so there's never a window without MFA.
 
### Ticket 3: "I need access to Kevin's mailbox while he's out" (Maria Lopez)
Granted **Read and manage** (Full Access) on Kevin's mailbox. Changes can take up to 60 minutes. **Follow-up:** remove the access when Kevin returns, to prevent privilege creep.
 
| Permission granted | Mailbox opened by Maria |
|---|---|
| ![](screenshots/03-03-mailbox-full-access.png) | ![](screenshots/03-03b-maria-opens-kevin-mailbox.png) |
 
### Ticket 4: "Can I reply to patients as Front Desk?" (Tyler Brooks)
Tested **Send As**: the recipient sees only "Front Desk," not Tyler. (With **Send on Behalf**, they'd see "Tyler Brooks on behalf of Front Desk.")
 
| Sending as frontdesk@ | Received from "Front Desk" |
|---|---|
| ![](screenshots/03-04-send-as-permission.png) | ![](screenshots/03-04b-received-as-frontdesk.png) |
 
### Ticket 5: "Forward my email while I'm on leave" (Kevin Brown)
Forwarded Kevin's mail to `frontdesk@` and kept a copy in his mailbox. **Forwarding to outside addresses is blocked by default**, because attackers who take over a mailbox often set up forwarding to steal mail quietly.
 
![](screenshots/03-05-email-forwarding.png)
 
### Ticket 6: "I deleted an important email" (Tyler Brooks)
Showed both levels of recovery:
 
| Level 1: restore from Deleted Items | Level 2: recover after Deleted Items was emptied |
|---|---|
| ![](screenshots/03-06-recover-deleted-email.png) | ![](screenshots/03-06b-recover-from-recoverable-items.png) |
 
Recoverable Items are kept **14 days by default**. After that, recovery needs a retention policy or backup.
 
### Ticket 7: "Did my email to Maria go through?" (Tyler Brooks)
Ran a **message trace** in the Exchange admin center: Received → Processed → **Delivered** to Maria's Inbox.
 
![](screenshots/03-07-message-trace.png)
 
Two details:
- The sender shows as **frontdesk@**, not Tyler, because Send As messages are logged under the shared mailbox. Searching by the user's own name would find nothing.
- The list shows **local time** and the details show **UTC**. They're the same moment, but it's easy to misread the date.
 
### Ticket 8: "Why can't I sign in?" (Daniel Kim)
Entra sign-in logs showed **error 50126: invalid username or password**. The sign-in stopped at the password step, so the MFA policy never came into play. The problem was the password, not MFA.
 
![](screenshots/03-08-sign-in-log-failure.png)
 
---
 
## Phase 4: Offboarding a departing employee
 
**Scenario:** Marcus Green (Billing) has left. His manager, Priya Patel, needs his email.
 
| Step | Action | Why |
|---|---|---|
| 1 | Block sign-in | Stops new sign-ins immediately |
| 2 | Revoke sessions (Entra) | Blocking stops *new* sign-ins; revoking ends *existing* sessions on any device |
| 3 | Reset password (not shared with anyone) | Old password can't be reused |
| 4 | Convert mailbox to shared | Keeps his email without a license |
| 5 | Give Priya **Read and manage only**, no Send As | Least privilege: she needs to read his email, not send as him |
| 6 | Remove license (only after step 4) | Frees a license. Removing it first would schedule the mailbox for deletion |
| 7 | Remove from all groups | No leftover access if the account is ever re-enabled |
 
| Revoke sessions | Password reset | Mailbox converted |
|---|---|---|
| ![](screenshots/04-02-revoke-sessions.png) | ![](screenshots/04-02b-reset-password.png) | ![](screenshots/04-03-convert-to-shared.png) |
 
| Manager access | License removed (15 of 25 now free) |
|---|---|
| ![](screenshots/04-04-manager-access.png) | ![](screenshots/04-05-license-removed.png) |
 
| Groups before | Groups after |
|---|---|
| ![](screenshots/04-06a-groups-before-removal.png) | ![](screenshots/04-06-groups-removed.png) |
 
**Final state:** account disabled, **0 groups, 0 apps, 0 roles, 0 licenses**, email preserved for his manager. The account was kept, not deleted, so the converted mailbox stays available.
 
![](screenshots/04-08-marcus-final-state.png)
 
The group removal even showed up later in Teams, where the org-wide team listed "Unknown User was removed from the team."
 
---
 
## Phase 5: Microsoft Teams
 
Created a private **Front Desk Team** (`frontdeskteam@`, separate from the `frontdesk@` shared mailbox) with Sofia as owner.
 
**Finding:** right after creation, the admin center listed it as a group with no Teams icon. It only became a team after a refresh. **Every team is a Microsoft 365 group, but not every Microsoft 365 group is a team.**
 
| Team created | Channel and post (as Sofia) |
|---|---|
| ![](screenshots/05-01-team-created.png) | ![](screenshots/05-02-channel-and-post.png) |
 
### Ticket: "I can't see the Front Desk team" (Maria Lopez)
Maria wasn't a member. After confirming with the team owner, I added her, and the team appeared in her Teams.
 
| Before | Fix | After |
|---|---|---|
| ![](screenshots/05-03a-maria-no-team.png) | ![](screenshots/05-03-member-added.png) | ![](screenshots/05-03b-maria-sees-team.png) |
 
New members only see the **General** channel at first. Other channels are under "See all channels," which is a common follow-up question.
 
![](screenshots/05-04-teams-admin-center.png)
 
---
 
## Key lessons
 
1. **Read the error details.** "Something went wrong" became a specific cause once I opened More details.
2. **Check Service health, but match it to the symptom.** Same service doesn't mean same problem.
3. **Resetting MFA doesn't enforce MFA.** Enforcement comes from security defaults or Conditional Access.
4. **Test policies before enforcing them,** and always protect against locking out admins.
5. **Least privilege everywhere:** security groups without email, Read and manage without Send As, temporary access with a removal date.
6. **Order matters in offboarding:** block access first, preserve data before removing licenses.
7. **Permissions take time.** Mailbox and group changes can take up to an hour to apply.
 
---
 
## Résumé bullets
 
- Administered a Microsoft 365 Business Premium tenant: provisioned 10 users via single and bulk CSV import, managed licensing, and configured Microsoft 365 groups, distribution lists, security groups, and shared mailboxes
- Resolved common end-user tickets including password and MFA resets, mailbox delegation, Send As, email forwarding, deleted-item recovery, and message tracing
- Found that MFA was not being enforced and deployed a Conditional Access policy requiring MFA for all users, with admin lockout protection; verified enforcement in Entra sign-in logs
- Performed a full user offboarding: blocked sign-in, revoked sessions, converted the mailbox to shared, granted least-privilege manager access, reclaimed the license, and removed all group memberships
- Diagnosed sign-in failures and portal errors using Entra sign-in logs, error codes (50126), Service health, and Outlook error details
- Created and managed Microsoft Teams teams, channels, and membership through the Microsoft 365 and Teams admin centers
 
