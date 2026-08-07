# Specialized Tools — Operator's Guide

This is the manual for the **staff / officials / officer** tools. If you have a special role, these are the consoles you'll use. Each section says **who can use it**, **where it is**, and **how to run it**.

> If a page redirects you back to the dashboard, you don't have that role. Access is granted by an admin — see [Granting access](#granting-access) at the end.

**Contents**
- [Treasury: how access works](#treasury-how-access-works)
- [Treasury Console](#treasury-console)
- [IRS — Taxpayer Services queue](#irs--taxpayer-services-queue)
- [IRS — helping with Direct File](#irs--helping-with-direct-file)
- [Economic Policy Levers (+ admin overrides)](#economic-policy-levers--admin-overrides)
- [Federal Budgets editor](#federal-budgets-editor)
- [OCC — Banking Regulations](#occ--banking-regulations)
- [OFAC — Sanctions (SDN list)](#ofac--sanctions-sdn-list)
- [FinCEN Console](#fincen-console)
- [Asset Freezing & Forfeiture](#asset-freezing--forfeiture)
- [Treasury Organization (admin)](#treasury-organization-admin)
- [Immigration Office (+ SSN issuance)](#immigration-office--ssn-issuance)
- [NCIC (law enforcement)](#ncic-law-enforcement)
- [EAS Console](#eas-console)
- [Congress Voting Console](#congress-voting-console)
- [Judiciary / PACER (court staff)](#judiciary--pacer-court-staff)
- [Security Clearances (NCSC) & FOIA task force](#security-clearances-ncsc--foia-task-force)
- [Department & State management](#department--state-management)
- [In-game enforcement tools (Roblox)](#in-game-enforcement-tools-roblox)
- [Granting access](#granting-access)

---

## Treasury: how access works

Almost every Treasury/IRS console shares one role: **Treasury access** (plus site admins, who always have it). One grant unlocks the Treasury Console, Economic Levers, Budgets editor, OCC Regulations authoring, OFAC management, FinCEN, and Asset Forfeiture. "IRS staff" is the same role.

- **Granted by:** an admin at `/admin/treasury`.
- **A few things are admin-only:** overriding the raw economy indicators (GDP/debt/CPI), and editing the **organization directory** (`/admin/treasury/org`).

---

## Treasury Console

**Who:** Treasury officials + admins · **Where:** `Sidebar → US Dept. of the Treasury → Treasury Console`

Your hub. At the top is a row of quick links to every other Treasury tool. On this page you can:

1. **Assess a resident.** Collect a tax directly from someone's **bank savings**. Enter their Discord ID, pick the tax type, and fill the figures (e.g., monthly income). It posts to their bank statement and tax history and generates a receipt. It fails if they don't have enough in savings.
2. **Set local income tax rates.** Each statutory band has a legal range; you pick the exact rate inside it (the lowest band is fixed). Rates apply to everyone's filings immediately.
3. **Review revenue.** Total collected, a breakdown by tax type, and a live ledger of recent collections (each row links to its receipt).

---

## IRS — Taxpayer Services queue

**Who:** IRS staff (Treasury access) + admins · **Where:** `IRS → Taxpayer Services Queue` (or the "Open the queue" card on the IRS hub)

This is the support "call center." Residents open tickets; you answer them.

**Working the queue**
- The top of the page shows counts: **Open / In Progress / Resolved**.
- Tickets are sorted **most-urgent first**, then most recently updated. Filter by status with the tabs.
- Each row shows the subject, category, requester, message count, **priority badge**, **assignment**, and status.

**Handling a ticket** (click into it):
- **Reply** in the thread — your reply is labeled "IRS Taxpayer Services" and automatically moves an Open ticket to **In Progress**.
- **Set status** — Open / In Progress / Resolved.
- **Assign to me** — claim the ticket (or Unassign). Assignment shows in the queue so staff don't collide.
- **Set priority** — Low / Normal / High / Urgent. Urgent floats to the top of everyone's queue.

**Tip:** the *Taxpayer Advocate Service* category is for escalations — bump those to High/Urgent.

---

## IRS — helping with Direct File

Direct File is self-service for residents (`IRS → Start Direct File`): they enter monthly income, review the full breakdown (federal, local, transit, Social Security, Medicare), attest, and file — landing on a receipt. As staff you generally **don't file for them**; instead, walk them through it over a Taxpayer Services ticket. If someone can't cover the amount, tell them to move cash into **bank savings** first (Direct File and all taxes pull from savings). To collect on someone's behalf, use **Assess a resident** in the Treasury Console instead.

---

## Economic Policy Levers (+ admin overrides)

**Who:** Treasury officials + admins · **Where:** `Treasury Console → Economic Levers` (`/dashboard/treasury/economy`)

The national economy is a live model that drifts over real time. You steer it with **levers**; it is not set-and-forget — changes take effect on the next model tick.

**Levers (officials):**
- **Federal Spending Rate** — fiscal posture. Higher stimulates growth but adds debt and inflation.
- **Tax Policy Factor** — effective taxation. Higher cools inflation and narrows the deficit.
- **Money Supply Growth (%)** — higher feeds inflation.
- **Federal Reserve Policy Rate (%)** — higher cools inflation and slows GDP. *(Placeholder until the Fed becomes its own department.)*

Real tax revenue **reduces** debt and real published spending **increases** it, folded in automatically.

**Admin override:** admins also get an **Override Indicators** form to set **GDP, debt, CPI, and inflation** directly (values are sanity-clamped). This bypasses the simulation; the model resumes from whatever you set on the next tick. Use it to reset or dramatize the economy.

Everything you change here is visible to the public on **The National Economy** dashboard, including the **cost-of-living multiplier** that scales Work/Mine payouts.

---

## Federal Budgets editor

**Who:** Treasury officials + admins (public can view) · **Where:** `Sidebar → Federal Budgets` (`/dashboard/treasury/budgets`)

Publish appropriations per department. Pick a department, set **Allocated** and **Spent**, add a **fiscal note**, and publish.
- Non-classified budgets appear on the **public roll** (with allocated / spent / remaining).
- Tick **Classified** to keep a budget **secret** — it's hidden from the public entirely, though its spending still counts toward total federal spending in the economy model.
- Officials see every budget (including classified) plus grand totals.

---

## OCC — Banking Regulations

**Who:** Treasury officials + admins (public can view) · **Where:** `Sidebar → OCC Regulations`

Issue rules under the **Office of the Comptroller of the Currency**. Give each a **title, category** (Banking, AML/BSA, Consumer Protection, Securities, Sanctions, Other), **status**, optional **effective date**, and the **full text**.
- **Draft** regulations are hidden from the public — use drafts to stage rules.
- **Effective** publishes them; **Repealed** marks them struck but keeps the record.

---

## OFAC — Sanctions (SDN list)

**Who:** Treasury officials + admins (public can view) · **Where:** `Sidebar → OFAC Sanctions`

Maintain the **Specially Designated Nationals** list.

**Designate a party:** choose the **type** (individual, organization, government, vessel, aircraft) and a **sanctions program** (the reason), enter the **name**, optionally link a member by **Discord ID**, and add aliases/notes.
- Active entries show on the **public list**.
- **Remove (de-list)** deactivates an entry without deleting it; **Re-list** brings it back.

Sanctioning someone usually pairs with freezing their assets — there's a shortcut to the **Asset Forfeiture** console on this page.

---

## FinCEN Console

**Who:** Treasury officials + admins · **Where:** `Sidebar → FinCEN`

File and track Bank Secrecy Act reports.
- **SAR** — Suspicious Activity Report (subject + narrative).
- **CTR** — Currency Transaction Report (**requires the transaction amount**).
- **Advisory** — a general FinCEN advisory (no subject).

Each filing gets a **filing number** and a status (Filed / Under Review / Closed). The list below shows every filing with its narrative.

---

## Asset Freezing & Forfeiture

**Who:** Treasury officials + admins · **Where:** `Sidebar → Asset Forfeiture` (`/dashboard/treasury/forfeiture`)

**Real enforcement** — these actions actually change bank, garage, and property.

Pick the **acting office** and a **reason** (tax delinquency, sanctions, court order, criminal/civil forfeiture, money laundering, other) on any action.

**Freeze / Unfreeze** (tab 1)
- **Freeze** an account by Discord ID: the holder can no longer **withdraw or transfer**. Deposits and government collections still go through. They see a red banner on their Bank page.
- **Unfreeze** to lift it.

**Seize Funds** (tab 2)
- Debit a set amount from someone's **bank savings** to the Treasury. This **bypasses a freeze** (a freeze stops the holder, not the government) and posts as a "forfeiture" line on their statement.

**Seize Vehicle** (tab 3)
- Enter the owner's Discord ID and the **exact vehicle name** from their garage. The car moves into Treasury custody.

**Seize Property** (tab 4)
- Enter the **Property ID**. Ownership moves to the Treasury, any tenancy ends, and it's marked seized.

**Held by the Treasury** — a list of every seized car/house with a **Return to owner** button that restores ownership. **Action Ledger** — a full audit trail of every freeze, seizure, and return.

> Cash forfeiture is not reversible from here; vehicles and property are (via Return). Double-check the Discord ID / Property ID before you seize.

---

## Treasury Organization (admin)

**Who:** Admins only · **Where:** `/admin/treasury/org` (link from `/admin/treasury`)

Build the org chart shown in the public **Directory**. It starts empty.
- **Load recommended template** seeds a full researched structure (Secretary, Departmental Offices → TFI → FinCEN/OFAC, OCC, Bureau of the Fiscal Service, TTB, IRS). Then prune/edit it.
- **Add an office:** choose a parent (or top level), a **type** (department/office/bureau/agency/division), a name, a role/description, and an order number (controls sort).
- **Edit** any node inline; **Delete** removes it (you must remove or reassign its children first).
- **Clear all** wipes the chart to start over.

---

## Immigration Office (+ SSN issuance)

**Who:** Immigration officers + admins · **Where:** `Civic Services → Immigration Office`

Review applications and issue documents.
- **Review queue:** filter Pending / All / Approved / Denied. Open an application to **Approve** (enter officer name/badge and an expiration) or **Deny** (with a reason). You can reopen or revoke.
- **Issue directly:** grant a visa, green card, or citizenship to any member outright (no application), overwriting any existing document of that type.
- **SSN (DHS):** when approving or issuing a **green card** or **citizenship**, there's an "Assign a Social Security Number" checkbox (on by default). Leave the field blank to **auto-generate**, or type a specific SSN. It's stored on the person and shown **masked** on their record, the office queue, and their tax receipts. Visas never get an SSN.

---

## NCIC (law enforcement)

**Who:** NCIC access holders · **Where:** `Civic Services → NCIC`

The law-enforcement terminal: search **civilian records, vehicle registrations, and criminal history**, and view **active warrants**. Officers can also file a **new civilian record** for someone who hasn't self-registered. (Citations and arrests made in-game automatically add history entries here when the subject has a civilian record.)

---

## EAS Console

**Who:** EAS issuers / managers + admins · **Where:** `Justice & Safety → EAS Console`

Issue **Emergency Alert System** broadcasts that appear across the site as an alert overlay. Use for city-wide emergencies and drills.

---

## Congress Voting Console

**Who:** Members of Congress (and presiding officers / committee chairs) · **Where:** `Governance → Congress → Voting Console`

- Members **verify with their Congress PIN**, then cast **Aye / Nay / Abstain** on the measure on the floor.
- If you're **presiding** (or **chairing** a committee), you can run the floor or the committee session from here.
- Bills, committees, nominations, joint sessions, and member profiles are elsewhere in the Congress section.

---

## Judiciary / PACER (court staff)

**Who:** Court staff (federal); state court roles for state cases · **Where:** `Justice & Safety → Judiciary → PACER`

- **PACER** — court staff **sign in** to file federal cases and post entries to the docket; everyone else can search and track cases.
- **State courts** (`Justice & Safety → Court`) handle cases tied to civilian/NCIC records — including the tickets/arrests filed from in-game enforcement (keyed to the arrest's case).
- Composition of the U.S. Courts and the Supreme Court bench are reference views in the same section.

---

## Security Clearances (NCSC) & FOIA task force

**Who:** ODNI/NCSC reviewers; DoJ–ODNI task-force reviewers · **Where:** Executive Branch section

- **NCSC Review Desk** — adjudicate security-clearance applications. Every account starts at public access; higher levels are applied for and, on approval, an active clearance is minted on the applicant's account.
- **FOIA Task Force** — the joint DoJ–ODNI review desk. The NCSC judges whether releasing records is consistent with national security; OIP enforces that judgment before any department is served the request.

---

## Department & State management

**Who:** Department leadership; state leadership (governors) · **Where:** `Governance → Departments` / `Governance → States`

- **Manage Department** — members, ranks, applications, finances (bank, budget, payroll/salaries), and the public profile. Permissions are per-rank (manage members, manage ranks, review applications, edit department, manage finances).
- **Manage State** — a state's governor/cabinet manage the state and create its departments; each state has its own DMV and NCIC access.
- **Careers / Applications** — recruiting departments accept applications here; leadership reviews them.

---

## In-game enforcement tools (Roblox)

**Who:** Officers in the Roblox game · **Where:** Roblox (StarterPack tools)

Two Studio-built tools drive the Tickets & Bookings / court records:

- **Traffic Citation Book** — click a subject, fill the form (violation with auto-filled fine, speed/posted speed, vehicle + plate, location, fine, notes), and submit. It files a citation to the site.
- **Arrest Tool** — click a subject to **cuff** them (locks movement, hands behind back, perp-walk in front of you). The form has **Book** (files the arrest report and releases) and **Release** (frees without filing). **Bail is set by the court**, not the arresting officer.

Both post to the site's enforcement API and create the records the subject sees under **Tickets & Bookings** (and, if they have a civilian record, a state-court case + NCIC history entry).

*(Setup for game owners: the enforcement server script needs the shared `API_KEY` attribute set and "Allow HTTP Requests" enabled in Game Settings.)*

---

## Granting access

**Admins** grant the specialized roles:
- **Treasury / IRS staff** → `/admin/treasury`
- **Immigration officers** → `/admin/immigration`
- **NCIC, EAS, clearances, department/state roles, etc.** → their respective admin pages under `/admin`, or by assigning department ranks with the right permissions.

Site admins implicitly have every role. If you believe you should have access and don't, ask an admin to grant it — then reload the page (and, if you just changed roles, a fresh sign-in helps the session pick it up).
