LCM Pre-Checklist for Cloud CHGs
Verify CHG Risk Level is correctly set (Levels 3-6 require LCM approval)
Check adherence to technical standards and deployment best practices
Confirm all Configuration Items (CIs) are correctly related
Ensure supporting team tasks are included for implementation/validation
Validate change window duration includes sufficient contingency time
Meet all CM data quality requirements per the Data Quality Checklist
Confirm segregation of duties (Assignee is not the Approver)
Verify start date/time is accurate for expedited records (6-12 hour lead time

As a Cloud Engineer, I’ve synthesized the provided documentation into a concise summary of how the Local Change Manager (LCM) role functions within our workflow.

This is particularly relevant for our team when managing infrastructure changes (CHGs) that fall under Risk Levels 3–6.

🛠 Role Summary: Local Change Manager (LCM)
The LCM acts as the first line of technical validation for Change Requests (CHGs) within our assignment groups. Their primary goal is to ensure all cloud deployments or infrastructure modifications meet technical standards before they reach the Enterprise Change Management (ECM) level.

1. Key Responsibilities
Queue Management: Monitor the myTechExpress approval queue daily (M-F). For expedited changes, reviews should occur every 6–12 hours.

Technical Validation: Before approving, the LCM must verify:

Adherence to technical standards and best practices.

Correct Configuration Items (CIs) are linked.

Inclusion of necessary tasks for supporting teams.

Sufficient change window duration (including contingency time).

Communication: Socialize change process updates and CAB (Change Advisory Board) announcements with the broader engineering team.

2. Scope & Compliance
Applicability: LCM approval is triggered for CHG records with Risk Levels 3–6.

Workflow: LCM approval is required prior to ECM approval. Both records are created when the CHG moves to "Change Approval" state.

Audit & Segregation of Duties: An LCM cannot approve their own CHG record. If a Change Assignee is also an LCM, a different LCM from the group must perform the review to maintain audit compliance.

Performance Tracking: The data quality of our CHG records directly impacts the Infrastructure organization’s SLM Compliance KPI.

3. How to Onboard/Modify LCMs
If we need to add or remove an LCM for our cloud assignment groups:

Request: Open a Service Catalog request via myTechExpress.

Path: Select Modify Group Members -> Add/Remove -> Group: LCAB.

Approval: Change Management reviews the request; once approved, the user is added to the LCAB group and granted LCM permissions.

💡 Key Takeaway for the Team
To avoid deployment delays, ensure your CHGs are technically sound and follow the CM Data Quality Checklist. Since we require segregation of duties, we should aim to have at least 2–3 individuals within our team designated as LCMs to ensure coverage during vacations or high-volume periods.
