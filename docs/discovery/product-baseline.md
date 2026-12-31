# Multi-step Form — Product Discovery Baseline

- **Phase:** 02 — Product & Domain Discovery
- **Status:** Accepted following independent review and Product Owner approval
- **Final milestone:** 02.6 — Consolidation and Independent Review (complete)
- **Publication:** Not authorized or performed

Milestones 02.1–02.6 are complete. No blocking product requirements remain. Deferred implementation choices and outstanding release verification are listed separately below; Phase 02 acceptance does not authorize implementation or public persistence.

## Confirmed vision and scope

- The primary portfolio goal is to demonstrate a complete, realistic multi-step user journey that showcases both UX/UI design and software development.
- Figma is the visual reference, not the complete product specification.
- The application accepts and persists **Subscription Requests** (see [glossary](../../GLOSSARY.md)). Persistence is an explicit portfolio objective that demonstrates full-stack development.
- Visitors can complete and submit the form without registration or authentication. The product explicitly encourages them to use fictional contact details.
- The first release includes four stages: personal information, plan and billing selection, add-on selection, and review before submission. A successful journey ends with an in-app confirmation. Keep the scope proportional to a portfolio application.

## Confirmed domain rules

- The **Form Draft**, the **Intended Submission** of a reviewed draft, each **Submission Attempt**, and the saved **Subscription Request** are distinct concepts. This distinction does not decide whether drafts or individual attempts are retained, or how any data is organized in storage.
- Each **Subscription Request** represents one **Subscription Configuration**: exactly one **Plan**, exactly one **Billing Period**, and zero or more distinct **Add-ons**. An **Add-on** cannot replace the required **Plan**.
- The selected **Billing Period** applies to the entire configuration. Displayed prices and totals for the **Plan** and any selected **Add-ons** use the same interval. It is not a schedule of actual charges.
- Every **Add-on** offered for a **Billing Period** is compatible with every **Plan** and can be selected independently of other add-ons.
- The **Recurring Total** is the sum of the applicable catalog prices for the **Plan** and all selected **Add-ons** in the selected **Billing Period**. The approved Yearly prices already include the promotion.
- A persisted **Subscription Request** contains the entered **Personal Information** (Name, Email Address, and Phone Number if supplied) and the selected **Subscription Configuration**, without retaining the displayed prices as a historical snapshot. Revised Q14 supersedes the earlier decision to exclude personal information from persistence.

## Confirmed functional requirements

- The personal-information stage requires **Name** and **Email Address**. Name must be non-empty after trimming; single-word names are accepted. Email is checked for syntax, not mailbox existence. **Phone Number** is optional; when supplied, it must have 7–15 digits and may include a leading `+`, spaces, hyphens, and parentheses. These checks validate format, not identity or contactability.
- Maximum lengths are 100 characters for Name after trimming, 254 characters for Email Address, and 32 characters for Phone Number including formatting. Give validation feedback for values that exceed these limits; do not silently truncate them.
- The first-release **Plans** are Arcade, Advanced, and Pro. Each is available with both Monthly and Yearly **Billing Periods**.
- The first-release **Add-ons** are Online service, Larger storage, and Customizable profile. All are optional and available for both Monthly and Yearly billing.
- A fresh **Form Draft** starts with Monthly billing and no selected **Plan** or **Add-ons**.
- Numbered step indicators are non-interactive. They communicate the current stage accessibly; visitors navigate using explicit form controls.
- **Next Step** validates the current stage and blocks advancement if any applicable requirement is unmet. Stage 1 requires valid personal-information entries, stage 2 requires a selected **Plan**, and stage 3 permits zero **Add-ons**. Show errors next to the relevant field or selection only after the first advancement attempt on that stage. Once displayed, update the feedback as the visitor corrects the input.
- **Go Back** appears on stages 2–4 and returns to the immediately preceding stage without validating the current stage or clearing the **Form Draft**. Stage 1 has no **Go Back** control.
- Changing the **Billing Period** preserves the selected **Plan** and **Add-ons**. Changing the **Plan** preserves the selected **Add-ons**. Applicable prices and the **Recurring Total** always reflect the current **Subscription Configuration**.
- Review shows the selected **Subscription Configuration**, applicable prices, and **Recurring Total**. A concise reminder before final submission explains that submitting also saves the **Personal Information** entered in stage 1. Do not repeat the entered values on Review; visitors can use backward navigation to check or correct them.
- **Change** on the review stage returns to Plan and billing selection. The visitor then follows the normal path through Add-on selection to Review, with existing valid selections preserved and no separate shortcut back to review.

### Authoritative prices and promotion

The currency is USD. Every Yearly price is ten times its Monthly price. The “2 months free” promotion describes the saving already included in the Yearly price compared with twelve months at the Monthly price. Do not apply another discount.

| Offering | Category | USD/month | USD/year |
| --- | --- | ---: | ---: |
| Arcade | Plan | 9 | 90 |
| Advanced | Plan | 12 | 120 |
| Pro | Plan | 15 | 150 |
| Online service | Add-on | 1 | 10 |
| Larger storage | Add-on | 2 | 20 |
| Customizable profile | Add-on | 2 | 20 |

## Confirmed submission rules

- Submit the entered **Personal Information** together with the selected **Subscription Configuration**. Before persistence, the server independently validates both using the agreed rules, including the field length limits and the catalog constraints on Plans, Billing Periods, and distinct Add-ons. Reject invalid submissions without saving or silently correcting them. The approved catalog remains authoritative for prices.
- While a **Submission Attempt** is pending, communicate its status accessibly, prevent edits and additional submissions through the form, and keep the displayed configuration consistent with the submitted draft.
- A submission is successful only when the **Subscription Request** has been durably persisted. The in-app confirmation communicates that a demonstration request was received, not that a real subscription was activated, and provides the **Private Request Reference**.
- For a confirmed temporary failure, state that the request was not saved, preserve the open **Form Draft**, and allow manual retry or backward navigation for corrections. Automatic retry is not required.
- Retries of the same **Intended Submission** result in at most one saved **Subscription Request**. If persistence already succeeded, recovery confirms the original result rather than creating another request. Deliberately new submissions may contain identical information and choices, subject to abuse safeguards.
- During recovery from an **Uncertain Submission Outcome**, keep the original **Intended Submission** unchanged. Editing requires explicitly leaving recovery. Do not silently treat modified information or selections as a retry of that submission.
- A refresh in the original form session must allow recovery of the original outcome without restoring **Personal Information**, automatically resubmitting the request, or providing a public lookup. Recovery may retain only the minimum non-personal information necessary to establish that outcome. If recovery confirms success, show the normal confirmation and original **Private Request Reference**, without exposing saved contact details.
- Recovery information expires when no longer necessary in the original form session, and no later than 24 hours after the first **Submission Attempt**. Expiry does not establish failure and must not allow a recovery operation to bypass duplicate-prevention safeguards. Saved requests remain subject to their separate seven-day active-storage policy.
- If the original outcome cannot be established, say it remains unconfirmed. Allow a deliberately new submission only after warning that the original request may already exist. Do not label this action **Retry** or describe the original outcome as a **Confirmed Submission Failure**.
- If a temporary abuse limit blocks an unsaved new submission, explain that it was not saved, preserve the open draft, and say when another attempt is possible if known. A blocked recovery attempt does not establish failure of the earlier uncertain submission.

## Representative acceptance scenarios

| Scenario | Expected outcome |
| --- | --- |
| Start a fresh form and submit a valid Plan with no Add-ons. | Monthly starts selected; no Plan or Add-ons are preselected. Zero Add-ons is valid. Confirmation follows a durable save and includes the **Private Request Reference**. |
| Choose Arcade, Online service, and Larger storage; use **Change** on Review to switch from Monthly to Yearly. | Keep the selections and proceed through Add-on selection to Review. The **Recurring Total** changes from USD 12/month to USD 120/year; no second promotional discount applies. Review does not repeat contact details. |
| Submit invalid personal information or a configuration containing an unsupported or duplicate choice. | Independent server validation rejects the submission without saving it or silently correcting it. |
| A temporary save failure is confirmed, or a new submission is blocked before saving. | State that it was not saved and preserve the open draft. A temporary save failure supports manual retry or correction; a temporary abuse block states when another attempt is possible if known. |
| The save succeeds but confirmation is lost; the visitor refreshes inside the original form session while recovery is still available. | Recover the original result without restoring contact details or resubmitting. Show the original reference. No second request is saved. |
| Outcome recovery is blocked, expires, or otherwise cannot establish the result. | Do not report that the original request failed. Any deliberately new submission must be clearly distinguished and preceded by a warning that the original request may exist. |
| A visitor requests early deletion without a reference and the operator cannot reliably verify it. | Report unsuccessful verification without confirming whether a record exists. Do not disclose or delete a record on that basis; the active-storage expiry still applies. |

## Confirmed privacy and lifecycle requirements

- Before personal-information entry, state that this is a portfolio demonstration, that submitted information will be stored, and that visitors should use fictional contact details. Before final submission, remind visitors that the personal information entered in stage 1 will also be saved, without displaying the entered values.
- Automatically delete saved **Subscription Requests** from active storage within seven days of successful persistence, whether or not the entries appear fictional. Retain only the approved **Personal Information**, **Subscription Configuration**, and minimum supporting information justified by private references, expiry, recovery, duplicate prevention, or approved abuse safeguards. Set purpose-appropriate retention limits for supporting information. Do not retain historical prices, redundant form payloads, or visitor activity histories.
- Limit access to saved requests to authorized project operators. No public request lookup or administration dashboard. Do not expose personal information through URLs, logs, analytics, or error reports. Require encrypted transport for submissions and operator access, and encryption at rest for stored personal information. Verify existing infrastructure protections before choosing any additional mechanism; custom application-level field encryption is not automatically required.
- Offer a private contact channel for early deletion of accidentally submitted personal information, including for visitors without a **Private Request Reference**. Proportionate manual verification is sufficient, with no dedicated request-management interface. A reference helps the operator identify a record but does not independently authorize deletion or give the visitor access to the record. Do not disclose or delete records based on unreliable identification or verification. Report unsuccessful verification without revealing whether a matching record exists; the normal seven-day expiry still applies.
- Public persistence requires proportionate abuse safeguards. Ordinary use stays account-free, and legitimate submissions and failure-recovery attempts must remain possible. Verified recovery operations for an existing **Intended Submission** do not consume the allowance for deliberately new submissions. Recovery operations have their own proportionate safeguards. Never repurpose entered personal-information fields for abuse prevention. Avoid retaining personal identifiers for safeguards by default. An exception requires documented necessity, alternatives, data collected, and retention period, plus explicit approval before public persistence.
- Preserve personal-information entries during ordinary stage navigation and recoverable failures while the form stays open. Do not restore those entries from application-managed persistent storage after a refresh or departure. Clear them from the **Form Draft** on confirmed success.

## Confirmed non-functional requirements

- Target WCAG 2.2 AA for the complete journey, including navigation, validation, pending submission, failure recovery, and confirmation. Verify with appropriate automated and manual checks. Do not claim conformance before it is sufficiently verified.
- Target current stable Chrome, Edge, Firefox, and Safari on desktop, Safari on iOS, and Chrome on Android. Support intermediate widths, short viewports, and accessibility-related zoom and reflow. Figma viewport sizes are design references, not fixed breakpoints. Aim to verify a complete journey on each targeted browser. Document actual browser and device coverage, untested targets, and discovered limitations. Resolve blocking accessibility and compatibility defects before the affected journey is considered release-ready.
- Mobile laboratory targets are LCP ≤2.5 seconds, CLS ≤0.10, and visible feedback within 200 ms for representative local interactions. Use a production build, a mobile viewport around 375 CSS pixels wide, 4× CPU slowdown, and a fixed network profile around 1.6 Mbps download and 150 ms round-trip latency. Document the setup and report the median of five cold-load runs for load and layout metrics. Treat interaction timings as lab measurements, not verified field INP.
- Acknowledge submission and recovery promptly, target a definitive outcome within three seconds in healthy test runs, and provide an actionable status update after ten seconds without an answer. Ten seconds does not establish failure or authorize duplicate submission. Define reproducible healthy and delayed-response scenarios during implementation planning. Production traffic metrics, formal service-level guarantees, and perfect Lighthouse scores are not required.
- Keep public persistence disabled until testing with fictional data verifies the agreed privacy, validation, active-storage retention, duplicate-prevention, and abuse-prevention requirements. The personal-information notices and private early-deletion contact channel must be in place. Before enabling public persistence, assess the retention and access protections of any infrastructure-managed copies containing personal information. Verification of active-storage deletion does not establish backup deletion or retention. User-facing notices must accurately reflect the findings; do not make unsupported deletion guarantees.
- Collect only the minimum non-personal operational information needed to understand submission, recovery, and abuse-prevention behavior. No session replay, visitor profiling, or logging of personal-information payloads. Vercel Analytics is disabled by default for the first release unless a pre-release review establishes a necessary purpose and verifies compatibility with the privacy requirements. Do not modify the integration during discovery.

## First-release exclusions

- Real subscription activation and payment processing.
- Add-on quantities and shopping cart functionality.
- Plan-specific add-on restrictions, add-on dependencies, exclusive combinations, and bundles.
- Historical pricing, price versioning, financial records, redundant form payloads, and visitor activity histories.
- Catalog administration and additional offerings.
- Confirmation emails, request management, administration dashboards, and subscription management.
- Recovery across devices, browsers, or unrelated form sessions.

## Design evidence for functional discovery

These are Figma observations, not approved requirements. Codex inspected the [Workflow page](https://www.figma.com/design/b8lzPM3WIObE0L6Fh6zV6N/?node-id=24160-184) read-only, including Steps 1–4 across mobile, tablet, and desktop and selected component examples.

- [Step 1](https://www.figma.com/design/b8lzPM3WIObE0L6Fh6zV6N/?node-id=24161-2104) shows **Name**, **Email Address**, and **Phone Number**, without required or optional markers. A separate [Name error example](https://www.figma.com/design/b8lzPM3WIObE0L6Fh6zV6N/?node-id=24160-706) says “This field is required.” Tablet shows Go Back on Step 1; mobile and desktop do not.
- [Step 2](https://www.figma.com/design/b8lzPM3WIObE0L6Fh6zV6N/?node-id=24164-2953) shows Monthly and Yearly and the Plans Arcade, Advanced, and Pro, at $9, $12, and $15 per month respectively. A [yearly Arcade example](https://www.figma.com/design/b8lzPM3WIObE0L6Fh6zV6N/?node-id=26181-1086) shows $90 per year and “2 months free.” Yearly prices for Advanced and Pro were not verified.
- [Step 3](https://www.figma.com/design/b8lzPM3WIObE0L6Fh6zV6N/?node-id=24164-2955) shows Online service, Larger storage, and Customizable profile, at $1, $2, and $2 per month respectively. A [yearly summary example](https://www.figma.com/design/b8lzPM3WIObE0L6Fh6zV6N/?node-id=26197-1126) shows Online service at $10 per year and Larger storage at $20 per year. Yearly pricing for Customizable profile was not verified. The inspected prices show a dollar sign, not a currency code.
- The flow illustrates Arcade with Online service and Larger storage selected. The [monthly review](https://www.figma.com/design/b8lzPM3WIObE0L6Fh6zV6N/?node-id=24164-2956) shows $12 per month for that combination; the yearly example shows $120 per year. The example selections are not specified product defaults.

## Consolidation and handoff

### Superseded or clarified during discovery

- Revised Q14 and Q34 supersede the earlier exclusion of **Personal Information** from submission and persistence. The encouragement to use fictional details remains in force.
- Q63 resolves the provisional Review direction: show configuration and prices and explain what is saved, without repeating the entered contact details.
- Figma examples are not product defaults, authoritative prices, or a navigation specification. The confirmed functional and pricing rules above govern where they differ from the examples.
- The 24-hour recovery limit is not the seven-day active-storage limit for saved requests. Neither establishes the retention of infrastructure-managed copies, and recovery expiry is not a confirmed failure.

### Outstanding product decisions

None identified after Q63–Q68 or during independent review.

### Independent review and acceptance

A fresh, read-only Codex reviewer checked this baseline and the glossary against the agreed decisions from Q1–Q68. The review found no blocking contradictions or unapproved architecture choices. It verified the final clarifications that the total uses the approved catalog prices and that the two notices have distinct purposes: pre-entry disclosure and fictional-data guidance, and a concise pre-submit reminder that the entered contact details will be saved without displaying them again.

The review covers the discovery documents, not an implemented product or its release evidence. The Product Owner explicitly accepted the Phase 02 baseline following independent review. Publication requires separate explicit authorization.

### Deferred implementation decisions

- Exact copy and layout of storage notices within the approved disclosure requirements.
- Private reference format, choice of private contact channel, and the manual verification procedure, including how to evaluate inquiries without a reference without revealing record existence.
- Minimum supporting information and its purpose-specific retention limits. Determine how recovery and duplicate prevention relate without allowing recovery expiry to bypass duplicate safeguards. This does not change the 24-hour recovery limit or the separate seven-day policy for saved requests.
- Exact abuse limits and mechanisms for new submissions and recovery. Any exception to the default on personal identifiers requires the documented justification and explicit approval specified above.
- Any additional encryption mechanism after verifying existing protections, and how to implement and verify active-storage deletion.
- Reproducible healthy and delayed submission and recovery test conditions, test tooling, and the final selection of test environments and devices.

### Outstanding verification before release

- Verify encrypted transport and at-rest protection and assess any infrastructure-managed copies containing personal information for retention and access protections. Ensure the notices reflect verified findings.
- Verify the public-persistence launch conditions with fictional data, including the notices and the private early-deletion contact channel. Verify and document accessibility, compatibility, and laboratory performance evidence without overstating coverage.
- Evaluate whether Vercel Analytics has a necessary purpose and meets the privacy requirements before enabling it. It is not enabled by default for the first release.

Deferred decisions and verification work do not relax the approved product requirements or release gates.
