# Server-side authorization evidence

On 2026-12-08 Taipei time, the Operator account opened Equipment Tag Browser in an isolated Perspective session and invoked its normal Stage Row action with no row selected. Filtered Gateway wrapper log observations are below. Timestamps were correlated with the test clicks. Editor and production data were omitted.

| Time | Gateway observation |
|---|---|
| 01:44:36 | Stage Row blocked. Supervisor access required. |
| 01:44:44 | Stage Row blocked. Supervisor access required. |
| 01:46:16 | Stage Row blocked. Supervisor access required. |

Source inspection of the deployed Tag Browser view found that the Gateway-scoped event returns before appending to the pending list when its Supervisor check fails. The production-write entry point in the TagBrowser script also checks Supervisor. An empty Save Changes click was exercised without a conclusive visible or log result. No tag row, live stage item or write confirmation was submitted.

This verifies the tested staging rejection and its early return. It does not verify direct invocation of production write functions, save enforcement through an approved fixture, or unrelated application state. No bypass-style probes were performed.


## Named Query configuration

The 24 deployed Named Query resources contain 15 Query and 9 UpdateQuery definitions. The inspected permission entries have blank role and zone fields. That configuration does not establish role-specific enforcement along the action call chains. Two Gateway message handlers and two reporting resources were inventoried. Their complete caller identity and authorization paths were not established, and no live invocation was used to test them. Relevant reviewed resource hashes are in REVIEWED-RESOURCE-HASHES.csv.
