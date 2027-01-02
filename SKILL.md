---
name: insurance-claims-management-playbook
description: >-
  Build a free Insurance Claims Management module on Semantius. Also use for
  requests to build insurance claims, claims processing, claims adjuster or
  first notice of loss systems, in any wording. Typical entities: Claim
  Parties, Claims, Contacts, Policies, Claim Payments, Reserves, Reserve
  Changes, Policy Coverages, Exposures, Damaged Property, Claim Assignments,
  Adjusters, Claim Letters, Letter Templates, Vendor Assignments, Vendors,
  Recoveries, Subrogation Cases, Authority Limits. Agent-first system of
  record: entities, relationships, roles, permissions, rules and business
  logic, from a data model driven by metadata.
---

# Insurance Claims Management Playbook

Build an Insurance Claims Management module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Claims. Record each reported loss with its policy, date, cause and the
  people involved, each in their role, and work it until it is closed.
  Entities: Claim Parties, Claims, Contacts, Policies. Enums: Cause of Loss,
  Closing Reason, Line of Business, Party Role, Report Channel.
- Claim payments. Request, approve and record payments to claimants and
  others on a claim. Entities: Claim Payments, Contacts. Enums: Cost Category,
  Payment Method.
- Claim reserves. Set aside the expected cost of a claim and record each
  change with its reason. Entities: Reserves, Reserve Changes. Enums: Cost
  Category.
- Coverage verification. Check the loss against the coverages, limits and
  deductibles of the policy. Entities: Policy Coverages, Policies. Enums:
  Coverage Type.

**Common:**

- Exposures. Split a claim into one part for each claimant and coverage,
  each with its own status. Entities: Exposures, Claim Parties, Policy
  Coverages. Enums: Coverage Type.
- Damaged property. Record each damaged vehicle, building or other item of a
  claim, with its details and the damage. Entities: Damaged Property. Enums:
  Property Type.
- Claim assignments. Give each claim to one or more adjusters and keep who
  was responsible, in which role and from when. Entities: Claim Assignments,
  Adjusters. Enums: Assignment Role.
- Claim letters. Write letters from approved templates and keep what was
  sent to whom and when. Entities: Claim Letters, Letter Templates, Contacts.
  Enums: Letter Type.
- Vendor assignments. Send work on a claim to outside adjusters, appraisers,
  contractors and other vendors, and follow it. Entities: Vendor Assignments,
  Vendors. Enums: Vendor Service.
- Subrogation. Recover what was paid from the party at fault or its insurer.
  Entities: Recoveries, Subrogation Cases, Claim Payments, Contacts. Enums:
  Recovery Type.
- Authority limits. Set how much each adjuster may reserve and pay without
  approval. Entities: Authority Limits, Adjusters, Claim Payments, Reserves.
  Enums: Cost Category, Line of Business.

**Also available:**

- Injuries. Record who was hurt, how, and which part of the body. Entities:
  Injuries, Body Parts, Claim Parties. Enums: Injury Type.
- Lawsuits. Follow each lawsuit on a claim with court, parties, counsel,
  court dates and outcome. Entities: Lawsuits, Contacts, Court Dates, Vendors.
- Coverage decisions. Record whether coverage is accepted, denied or under
  reservation of rights, with the reasons. Entities: Coverage Decisions,
  Policy Coverages. Enums: Denial Reason.
- Reserve and payment approvals. Send reserves and payments to a supervisor
  to approve or reject, and keep the decision. Entities: Approval Requests,
  Claim Payments, Reserves.
- Inspections. Schedule inspections of the damage and record the findings.
  Entities: Inspections, Damaged Property, Vendors.
- Settlement offers. Record each demand and offer with amount, date and
  answer until an amount is agreed. Entities: Settlement Offers, Claim
  Parties.
- Damage estimates. Keep each repair or replacement estimate for the damage
  and compare the versions. Entities: Damage Estimates, Damaged Property,
  Vendors.
- State deadlines. Set up the deadlines each state sets for handling claims
  and follow the ones due on each claim. Entities: Claim Deadlines, State
  Deadline Rules, States. Enums: Line of Business.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Fraud referrals. Entities: Fraud Referrals.
- Catastrophes. Entities: Catastrophes.
- Document requests. Entities: Contacts, Document Requests.
- Vendor invoices. Entities: Claim Payments, Vendor Invoices, Vendors.
- Claim file reviews. Entities: Adjusters, Claim File Reviews, Review
  Answers, Review Questions.
- Work plan templates. Entities: Work Plan Steps, Work Plan Templates.
- Claim teams. Entities: Adjusters, Claim Teams.
- Adjuster licenses. Entities: Adjuster Licenses, Adjusters, States.
- Medicare reporting. Entities: Claim Parties, Claim Payments, Injuries,
  Medicare Reports.
- Recorded statements. Entities: Claim Parties, Contacts, Recorded
  Statements.
- Liability assessments. Entities: Claim Parties, Liability Assessments.
- Claim evaluations. Entities: Claim Evaluations.
- Communications. Entities: Communications, Contacts.
- Salvage. Entities: Damaged Property, Recoveries, Salvage Items, Vendors.
- Complaints. Entities: Complaints, Contacts.
- Liens. Entities: Contacts, Liens.
- Recurring payments. Entities: Claim Payments, Payment Schedules.
- Assignment rules. Entities: Adjusters, Assignment Rules.
- Total loss valuations. Entities: Damaged Property, Total Loss
  Valuations.
- Fraud investigations. Entities: Fraud Investigations, Fraud Referrals.
- Payment lines. Entities: Claim Payments, Payment Lines.
- Clients. Entities: Client Instructions, Clients.
- Incidents. Entities: Incidents.
- Medical bills. Entities: Injuries, Medical Bills.
- Claim tags. Entities: Tags.
- Sanctions checks. Entities: Claim Payments, Contacts, Sanctions Checks.
- Standard starting reserves. Entities: Reserve Templates, Reserves.
- Lost time. Entities: Injuries, Lost Time Periods.
- Fraud indicators. Entities: Claim Fraud Indicators, Fraud Indicators.
- Recovery reserves. Entities: Recovery Reserves.
- Time tracking. Entities: Adjusters, Time Entries.
- Deductible invoices. Entities: Deductible Invoices.
- Medical treatments. Entities: Injuries, Medical Treatments.
- Claim disputes. Entities: Claim Disputes.
- Client billing. Entities: Client Invoices, Clients, Time Entries.
- Litigation budgets. Entities: Lawsuits, Litigation Budgets, Vendor
  Invoices, Vendors.
- Medical diagnoses. Entities: Injuries, Medical Diagnoses.
- Reinsurance notices. Entities: Contacts, Reinsurance Notices.
- State injury reports. Entities: Injuries, State Injury Reports, States.
- Additional living expenses. Entities: Living Expenses.
- Contents inventory. Entities: Contents Items.
- Loss funds. Entities: Claim Payments, Clients, Loss Fund Transactions,
  Loss Funds.
- Vendor quotes. Entities: Vendor Assignments, Vendor Quotes, Vendors.
- Adjuster skills. Entities: Adjuster Skills, Adjusters.
- Estimate line items. Entities: Damage Estimates, Estimate Lines.
- Fee schedules. Entities: Clients, Fee Schedule Lines, Fee Schedules.
- Injury evaluations. Entities: Claim Evaluations, Evaluated Damages,
  Injuries.
- Return-to-work plans. Entities: Injuries, Return-to-Work Plans.
- Vendor invoice lines. Entities: Vendor Invoice Lines, Vendor Invoices,
  Vendors.
- Work restrictions. Entities: Injuries, Work Restrictions.
- Trip disruptions. Entities: Trip Disruptions.
- Holidays. Entities: Claim Deadlines, Holidays, State Deadline Rules,
  States.
- Settlements. Entities: Claim Parties, Settlements.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Policy administration (Contacts, Policies, Policy Coverages, States)
- Accounting (Contacts, Policies, States, Vendors)
- Reinsurance management (Policies, Policy Coverages)
- Special investigations
- Medical bill review
- Workplace safety
- Leave management
- Insurance program management
- Actuarial reserving

Similar products: BriteCore, Five Sigma, Origami Risk, Snapsheet, Guidewire
ClaimCenter, VCA Software, FileHandler Enterprise, FileTrac Evolve.

**Notes (modeling facts the build applies):**

- Claim Parties records whether an injured claimant has Medicare, the
  Medicare number and the date it was reported (Medicare reporting law).
- Claim Parties records the date and result of the child support check
  (state child support laws).
- Claims records the date suspected fraud was reported to the state fraud
  bureau (state insurance fraud laws).
- Claims records the date the first report of injury was sent to the state
  (workers' compensation law).
- Claim Payments records the date and result of the sanctions check on the
  payee (federal sanctions rules).
- Damaged Property records the date a total loss vehicle was reported to the
  national title system (federal vehicle title law).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Policy lookup (Claims, Policies, Policy Coverages): Fetch the policy and
  its coverages from the policy system when a claim is opened.
- Payment processing (Claim Payments): Send approved payments to a bank,
  check printer or digital payment service and take back their status.
- Accounting export (Claim Payments, Recoveries): Send payments,
  recoveries and reserve changes to the accounting system.
- Claim history search (Claim Parties, Claims): Send the claim and its
  parties to an industry claims database and take back matching claims.
- Online loss reporting (Claims): Take loss reports and photos that
  policyholders send through a web page or app.
- Text messages with claimants (Claims, Contacts): Exchange text messages
  with claimants and keep them on the claim.
- Estimating system import (Damage Estimates): Send assignments to
  estimating software and take back the finished estimates.
- Sanctions screening (Claim Payments, Contacts): Check payees against the
  federal sanctions list before a payment goes out.
- Email filing (Claims): Take incoming emails and their attachments into
  the right claim.
- Letters as documents (Claim Letters, Letter Templates): Fill a letter
  template with claim data and produce a document to print or send.
- Medicare data exchange (Medicare Reports): Send Medicare queries and
  claim reports to the federal Medicare agency and take back the responses.
- Electronic signatures (Document Requests, Settlement Offers): Send
  releases and forms for electronic signature and take back the signed copy.
- Tax form filing (Claim Payments, Contacts): Prepare Forms 1099 for
  payees and file them with the IRS.
- Document reading (Claims): Read incoming documents automatically and
  fill in the facts on the claim.
- Medical bill review exchange (Medical Bills): Send medical bills to a
  bill review service and take back the allowed amounts.
- State injury report filing (State Injury Reports): Send workers
  compensation injury reports to state agencies electronically and bring the
  acknowledgment back.
- Data warehouse export (Claim Payments, Claims, Reserves): Send claim
  data to a data warehouse on a schedule.
- Vendor dispatch (Salvage Items, Vendor Assignments, Vendors): Send an
  assignment to a vendor network, such as an appraisal service or a salvage
  auction, and take back its status.
- Salvage auction assignment (Damaged Property, Salvage Items): Send a
  total loss vehicle to a salvage auction company and take back title and
  sale status.
- Claim status page (Claims, Document Requests): Let policyholders follow
  their claim and add documents through a web page.
- Fraud scoring (Claims, Fraud Referrals): Score each claim for fraud with
  a model or an outside service.
- Employee data import (Contacts, Lost Time Periods): Take employee and
  wage facts from the HR or payroll system of the employer for injury
  claims.
- Field measurements and photos (Damaged Property): Take in measurements
  and field records from a property measurement service.
- Recovery time benchmarks (Injuries, Lost Time Periods): Take the
  expected days off work for an injury from a disability guideline service.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `insurance-claims-management` ("Insurance Claims Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Fraud referrals, Catastrophes, Document requests, Vendor invoices, Claim
   file reviews and 48 more. Just ask if you want to see the full list."
   This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Exposures, Damaged property, Claim
   assignments, Claim letters, Vendor assignments, Subrogation, Authority
   limits), and apply any feature choices already named in the request. Also
   available features (Injuries, Lawsuits, Coverage decisions, Reserve and
   payment approvals, Inspections, Settlement offers, Damage estimates,
   State deadlines) are included only when the request or questionnaire
   chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features, each with what it does and the entities it
   holds, say "We recommend including all of these" and ask whether the user
   wants them all. The reply is "all", "none" or the features the user
   wants. After the answer, list the also available features the same way,
   without a recommendation, and ask "Do you want any of these too?" The
   reply is "none", "all" or the features the user wants. With one feature
   in a list, ask in the singular. An included feature brings all its
   entities and enums. A feature that is not included brings none of them.
   An entity that an included feature also has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Insurance Claims Management" with slug `insurance-claims-management`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.

   Before that response, write
   `insurance-claims-management-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
