# Commission 09.2 | Functional security verification

Target TP-IGN01, Ignition 8.3.4, TBMC / Lab Monitoring. Reused the four existing internal identities and their DPAPI-protected credentials. Each role used a fresh InPrivate browser session. No accounts, passwords, grants, equipment, batches, alarm setpoints or live tag configuration were changed.

## Results

- **Administrator** opened Gateway Platform Overview, User Sources and Identity Providers. The same named identity was denied Perspective Charts. Retain the separate Gateway entitlement. The supplied policy assigns application privileges separately, and the demonstration already has a distinct Supervisor account.
- **Supervisor** opened Main, Batch Setup, Tag Browser, Audit Trail and Reports. Observed Save/Load, Start/Hold/Complete and tag Stage/Save controls without submitting a live change. Screen access does not establish transaction authorization, report selection/export, or actual batch-audit review.
- **Operator** opened Main, Charts, Batch Setup and Tag Browser. Audit Trail was denied by direct route. The Tag Browser displayed both staging and save controls. With no tag row selected, a normal Stage Row click reached the Gateway handler and was rejected for missing Supervisor access. A Save Changes click with no staged items produced no independently attributable guard result. No confirmation or write was submitted. Alarm setpoint and other write-capable behavior remain unverified.
- **Viewer** signed in and opened Main. No tested batch command labels appeared in Main. Direct requests to Charts, Alarms, Reports, Audit Trail and Tag Browser were denied. Level 2 and 3 views have static Supervisor/User guards and are embedded components, with no separate routes configured. Their behavior on an actual equipment detail invocation was not verified.
- **Logout** was verified for Operator and Viewer by using the header label and then opening Main, which required authentication again. Anonymous Main access remains denied by the existing project requirement. See the separate inactivity record for the measured timeout result.
- **Credential handoff** was independently confirmed by the designated custodian, who selected the response confirming successful retrieval of all four entries. No password values were shared here. Account expiry remains an owner decision.

## Authorization evidence and limits

The Gateway-scoped Stage Row handler records its authorization decision before updating the pending list. The logged Operator denial returned before that update. The Save Changes event declares an early Supervisor guard, the confirmation view requires Supervisor, and the shared write function checks Supervisor before applying changes. Those source checks do not prove end-to-end save behavior. No live tag was selected and no write confirmation was submitted. No production-state comparison was performed for unexecuted actions.

The deployed batch control view requires Supervisor or User. The reviewed Main and detail resources were used to identify supported UI entries. The alarm-limits card requires Supervisor. These static observations cover the identified views and handler only. Named Query, report export and batch write authorization were not verified end to end. No approved isolated fixture was established for batch transactions, alarm actions, setpoint changes, tag saves or GMP report export. User Abort and Archive remain policy dependent. Operator Audit Trail denial was observed, while approval of the policy itself remains open.

Screenshots contain selected pixels from the live browser. Captions identify the scenario and capture time. Surrounding production content is omitted. Evidence only supports the controls and results visible in each image. The matrix records runtime and functional results separately.


The earlier 06Q.2 MariaDB fixture was an offline SQL validation and was shut down after that commission. It does not provide an authenticated Perspective environment or isolated tags and alarms for Commission 09.2. Available repo documents did not establish a currently approved end-to-end fixture for this commission.

The Operator remained authenticated past the configured inactivity interval and later showed Logged Out. Exact transition timing and trigger remain unverified. See INACTIVITY-RESULT.md.
