# Splunk SSH Activity Investigation

**Environment:** Authorized academic lab  
**Tools:** Splunk Enterprise, syslog over UDP 514, Kali Linux, Metasploitable  
**Focus:** Telemetry validation and cautious incident conclusions

## Investigation Question

Did the collected syslog telemetry support a finding of repeated failed SSH
password attempts?

## Lab Workflow

1. Configured the Metasploitable host to forward syslog events to Splunk.
2. Verified ingestion by searching the `syslog` sourcetype.
3. Generated controlled network and authentication activity from Kali Linux.
4. Searched for broad SSH activity using `sshd`.
5. Narrowed the search to `"Failed password"` and counted events by source.

## Observations

- Splunk received and displayed syslog events from the lab target.
- The `sshd` search returned connection-related events, including SSH protocol
  mismatch and missing-identification messages.
- The `"Failed password"` search returned no matching events in the captured
  evidence window.

![Splunk query returning no failed-password events](../evidence/splunk-validation-no-failed-password-events.png)

## Finding

The available evidence supported **SSH connection and protocol-negotiation
activity**, but it did not support a confirmed failed-password authentication
finding.

This distinction matters because an expected lab outcome is not evidence. A
zero-result search can mean the event did not occur, the event was not
collected, the query was incomplete, or the time range was wrong.

## Problems and Troubleshooting

- The lab systems used incompatible SSH protocol versions for some activity.
- A broad `sshd` search found events, while the more specific failed-password
  query did not.
- This required separating connection attempts from authentication failures
  instead of treating all SSH-related telemetry as one event type.

## Recommended Next Actions

1. Confirm the Splunk time range and target-host clock.
2. Generate one controlled failed login and verify the exact event text.
3. Confirm the relevant authentication log is forwarded and correctly parsed.
4. Build a detection only after validating the event field and source.

## What This Demonstrates

- SIEM search refinement
- Validation of expected detections against actual telemetry
- Recognition of incomplete evidence
- Clear distinction between observation and conclusion

