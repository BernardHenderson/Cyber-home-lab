title: Multiple Failed Login Attempts
id: demo-failed-login-bruteforce
status: experimental
description: Detects repeated failed login attempts from a single host or account.
logsource:
  product: windows
  service: security
detection:
  selection:
    EventID: 4625
  condition: selection
fields:
  - AccountName
  - IpAddress
  - WorkstationName
falsepositives:
  - User forgot password
  - Misconfigured service account
level: medium
