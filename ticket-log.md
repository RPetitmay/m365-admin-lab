# Microsoft 365 Help Desk Ticket Log
Tenant: robbenslab.onmicrosoft.com (fictional company: Rockland Dental Group)

## Phase 3: Help desk tickets
| # | User | Request | Steps taken | Result | Time | Screenshot |
|---|---|---|---|---|---|---|
| 1 | Sofia Rossi | "I forgot my password" | Verified identity → Active users → Reset password (auto-generated, require change at next sign-in) → gave temporary password to user securely (not by email) | Resolved | 5 min | 03-01-password-reset.png |
| 2 | Tyler Brooks | "I got a new phone, MFA doesn't work" | Required MFA re-registration in Entra. User was not prompted → root cause: no MFA enforcement in tenant. Disabled security defaults and created Conditional Access policy "Require MFA – All users" (admin excluded to prevent lockout). User prompted and registered Microsoft Authenticator. Verified in sign-in logs: policy result = Success. | Resolved | ~1 hr | 03-02 through 03-02i |
| 3 | Maria Lopez | "I need access to Kevin's mailbox while he's out" | Kevin Brown → Mail → Read and manage → added Maria Lopez (changes can take up to 60 min). Verified via Open another mailbox. Follow-up: remove access when Kevin returns. | Resolved | 5 min | 03-03, 03-03b |
| 4 | Tyler Brooks | "Can I reply to patients as Front Desk?" | Confirmed Tyler has Send As on frontdesk@ (granted when added as member). Sent test email with From = frontdesk@; verified Maria received it from "Front Desk." | Resolved | 10 min | 03-04, 03-04b |
| 5 | Kevin Brown | "Forward my email while I'm on leave" | Kevin Brown → Mail → Email forwarding → forward all to frontdesk@ (internal), keep a copy in mailbox. External auto-forwarding is blocked by default outbound spam policy. Follow-up: disable on Kevin's return. | Resolved | 5 min | 03-05-email-forwarding.png |
| 6 | Tyler Brooks | "I deleted an important email" | Level 1: restored from Deleted Items. Level 2: after deletion from Deleted Items, used "Recover items deleted from this folder" to restore from Recoverable Items (kept 14 days by default). | Resolved | 5 min | 03-06, 03-06b |
| 7 | Tyler Brooks | "Did my email to Maria go through?" | Exchange admin center → Mail flow → Message trace. Sender logged as frontdesk@ (Send As). Status: Delivered to Maria's Inbox. Noted UTC vs local time in results. | Resolved | 5 min | 03-07-message-trace.png |
| 8 | Daniel Kim | "Why can't I sign in?" | Entra → Sign-in logs → filtered to Daniel. Failure, error 50126 (invalid username or password); authentication stopped at password step, so MFA was never reached. Verified identity → reset password. | Resolved | 10 min | 03-08-sign-in-log-failure.png |

## Phase 4: Offboarding (Marcus Green, Billing)
**Request:** Marcus Green has left the company. Manager Priya Patel needs access to his email.

| Step | Action | Why | Screenshot |
|---|---|---|---|
| 1 | Blocked sign-in | Stops new sign-ins immediately | 04-02, 04-05 (status shown) |
| 2 | Revoked sessions (Entra → Users → Marcus Green → Revoke sessions) | Ends existing sessions on any device | 04-02-revoke-sessions.png |
| 3 | Reset password to a random value, not shared with anyone | Old password can't be reused | 04-02b-reset-password.png |
| 4 | Converted mailbox to shared mailbox | Keeps email without a license | 04-03-convert-to-shared.png |
| 5 | Granted Priya Patel Read and manage only (no Send As) | Least privilege | 04-04-manager-access.png |
| 6 | Removed Business Premium license (done after step 4) | Frees a license (15 of 25 available afterward) | 04-05-license-removed.png |
| 7 | Removed from All Staff, Billing Team, and robbenslab groups | No leftover access | 04-06a (before), 04-06 (after) |
| 8 | Verified final state in Entra | Disabled, 0 groups, 0 licenses, 0 roles, 0 apps | 04-08-marcus-final-state.png |

**Result:** Account disabled with no licenses, groups, roles, or apps; email preserved for the manager. Account kept (not deleted) so the shared mailbox remains available.

## Phase 5: Microsoft Teams
| # | User | Request | Steps taken | Result | Time | Screenshot |
|---|---|---|---|---|---|---|
| T1 | Front desk staff | Need a private team for scheduling | Created Front Desk Team (frontdeskteam@, Private; owner Sofia Rossi; members Kevin Brown, Tyler Brooks). Team icon appeared only after refresh: every team is a Microsoft 365 group, but not every group is a team. As Sofia, created Patient Scheduling channel and posted a reminder. | Resolved | 15 min | 05-01, 05-02 |
| T2 | Maria Lopez | "I can't see the Front Desk team" | Confirmed Maria wasn't a member → confirmed with owner (Sofia) → added Maria as member → team appeared in Maria's Teams. New members see only General by default; other channels are under "See all channels." Verified roles in Teams admin center. | Resolved | 10 min | 05-03a, 05-03, 05-03b, 05-04 |

## Earlier tickets from Phases 0–1
| # | User | Issue | Steps taken | Result | Screenshot |
|---|---|---|---|---|---|
| A | Admin | Exchange admin center wouldn't load ("Exchange Online application is disabled or unavailable") | Checked Service health (advisories EX1598977, EX1591961 not related); cleared browser cache; signed back in | Resolved | errors-exchange-admin-center-wont-load.png |
| B | Tyler Brooks | Outlook on the web: "Something went wrong" (OwaUserHasNoMailboxAndNoLicenseAssignedException) | Read error details; confirmed no license; assigned Business Premium | Resolved; mailbox ready in ~10 min | 01-04, 01-05 |
| C | Maria Lopez | Showed "Unlicensed" after creation even though a license was selected | Assigned Business Premium manually; verified in user list | Resolved | 01-03, 01-06 |
