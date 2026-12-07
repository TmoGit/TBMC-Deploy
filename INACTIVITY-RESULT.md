# Inactivity result

The Operator session began the no-input observation at 2026-12-08 01:46:21 Taipei time. The deployed Perspective resource specifies 15 minutes, a 10-second grace period and UserLogout. Passive browser inspection still showed the Operator identity at 1,021 seconds and again at 02:03:44. The user then reported logout. At 2026-12-08T02:10:26.0031428+08:00, browser inspection independently confirmed the Logged Out screen. The exact transition time and trigger were not captured.

Observed outcome: session logout confirmed. Timing result: FAIL against the configured 15 minutes plus 10 seconds in this run. Evidence: 29-idle-start.png, 30-idle-still-authenticated.png and 31-idle-logged-out.png. The test did not validate expiry of the underlying IdP session. [Inductive Automation Perspective Project Properties](https://docs.inductiveautomation.com/docs/8.3/ignition-modules/perspective/perspective-project-properties)
