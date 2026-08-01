# Case File 08: Linux Security Log Investigation

## Case Overview

| Case Detail | Information |
|---|---|
| Case ID | CF-08 |
| Investigation Type | Linux authentication-log review |
| Analyst | Jamaal Francis |
| Alert Source | Proactive home-lab investigation |
| Severity | Informational |
| Status | Closed |
| Investigated System | Ubuntu Linux |
| Log Source | `/var/log/auth.log` |
| Entries Reviewed | 305 |
| Final Disposition | Benign local authentication failures |

## Case Summary

I reviewed a real Ubuntu authentication log from my home lab to determine whether failed login attempts or administrator activity showed signs of unauthorized access.

The log contained four failed authentication attempts for `jakafrancis`, followed by four successful logins for the same user. The failures used `gdm-password` and `/dev/tty1`, showing that they came from the local Ubuntu desktop rather than a remote SSH connection.

I did not find SSH activity, unknown usernames, unauthorized account changes, failed `sudo` attempts, or suspicious administrator commands. Based on the available evidence, I classified the activity as normal local password-entry mistakes.

## Investigation Objective

My objective was to:

- Preserve a copy of the Ubuntu authentication log.
- Search for failed and successful authentication events.
- Determine whether the failures were local or remote.
- Check for SSH activity and unknown usernames.
- Review commands executed with administrator privileges.
- Check for account creation, deletion, or lockouts.
- Generate a SHA-256 hash for the preserved evidence.
- Decide whether the activity required containment or escalation.

## Scope of This Case

This case focused on reviewing a real authentication log and deciding whether normal activity should be escalated.

Unlike a confirmed brute-force incident, the evidence in this case did not show repeated remote SSH attempts, a suspicious source IP address, unauthorized access, or post-login persistence activity.

The goal was to recognize benign activity and avoid treating every failed login as an attack.

## Tools and Log Sources

- Ubuntu Linux
- Terminal
- `/var/log/auth.log`
- `grep`
- `wc`
- `sha256sum`

## Evidence Collected

| Evidence | Description |
|---|---|
| `01-case-file-workspace.png` | Case workspace and investigation folders |
| `02-auth-log-confirmed.png` | Confirmation that the authentication log existed |
| `03-authentication-failures-found.png` | Failed local authentication events |
| `04-successful-local-logins.png` | Successful local login events |
| `05-sudo-command-review.png` | Review of administrator commands |
| `06-evidence-integrity-hash.png` | SHA-256 hash creation |
| `07-preserved-evidence-files.png` | Preserved log and hash files |
| Preserved `auth.log` | Copy of the reviewed authentication log |
| `auth.log.sha256` | SHA-256 hash for the preserved log |

## Investigation Timeline

| Step | Action | Result |
|---|---|---|
| 1 | Created the case workspace | Organized evidence, screenshots, and notes |
| 2 | Confirmed the authentication log | Located `/var/log/auth.log` |
| 3 | Preserved a copy of the log | Protected the evidence used for the investigation |
| 4 | Counted the available entries | Identified 305 authentication-log entries |
| 5 | Searched for authentication failures | Found four failed local desktop attempts |
| 6 | Reviewed successful logins | Found four successful local logins for the same user |
| 7 | Checked for SSH and unknown-user activity | Found no related events |
| 8 | Reviewed `sudo` activity | Commands matched expected home-lab activity |
| 9 | Checked for account changes and lockouts | Found no suspicious changes |
| 10 | Generated and verified a SHA-256 hash | Integrity check returned `OK` |
| 11 | Evaluated the evidence | Classified the activity as benign |

## Evidence and Analysis

### Step 1 — Created the Case Workspace

I created separate folders for evidence, screenshots, and investigation notes.

Keeping the files separated made the investigation easier to organize and helped preserve the original evidence.

![Case File workspace](01-case-file-workspace.png)

### Step 2 — Confirmed the Authentication Log

I confirmed that Ubuntu was recording authentication events in:

```text
/var/log/auth.log
```

This log can contain local logins, SSH activity, failed authentication attempts, `sudo` commands, and other account-related events.

![Authentication log confirmed](02-auth-log-confirmed.png)

### Step 3 — Investigated Authentication Failures

I searched the preserved log for failed passwords, authentication failures, and invalid users.

The search identified four authentication failures involving `jakafrancis`.

The events used:

- `gdm-password`
- `/dev/tty1`

`gdm-password` is connected to Ubuntu’s graphical login screen, while `/dev/tty1` identifies a local terminal session. These details showed that the attempts came from the Ubuntu computer itself.

The events did not contain a remote source IP address or show an SSH connection.

![Authentication failures found](03-authentication-failures-found.png)

### Step 4 — Reviewed Successful Local Logins

I found four successful local desktop login sessions for `jakafrancis`.

These successful logins happened after the failed attempts and involved the same local user. This supported the explanation that the failures were caused by incorrect password entries before the user logged in successfully.

![Successful local logins](04-successful-local-logins.png)

### Step 5 — Checked for Remote or Unknown-User Activity

I checked the log for activity that could indicate a remote login attack, including:

- SSH authentication attempts
- Remote source IP addresses
- Invalid or unknown usernames
- Repeated failures against different accounts
- Successful remote access after failed attempts

I did not find any of these indicators.

Because there was no SSH activity or remote source address, the evidence did not support a remote brute-force attempt.

### Step 6 — Reviewed Administrator Commands

I reviewed the commands executed with `sudo`.

The commands matched activity I expected to see from my home lab, including Nessus administration and commands used to preserve the authentication log.

I did not find:

- Unfamiliar administrator commands
- Failed `sudo` password attempts
- Unauthorized software installation
- Suspicious permission changes
- Unexpected account creation or deletion

![Sudo command review](05-sudo-command-review.png)

### Step 7 — Created an Evidence-Integrity Hash

I generated a SHA-256 hash for the preserved authentication log and saved the result as:

```text
auth.log.sha256
```

A SHA-256 hash creates a digital fingerprint of a file. If the preserved log were changed later, its new hash would no longer match the saved value.

![Evidence-integrity hash](06-evidence-integrity-hash.png)

### Step 8 — Verified the Preserved Evidence

I verified the preserved log against its saved SHA-256 hash.

The integrity check returned:

```text
OK
```

This confirmed that the preserved authentication log still matched the file used during the investigation.

The evidence folder contained both the copied log and its hash file.

![Preserved evidence files](07-preserved-evidence-files.png)

## Investigation Findings

| Finding | Result |
|---|---|
| Authentication entries reviewed | 305 |
| Failed authentication attempts | 4 |
| Successful local logins | 4 |
| Account involved | `jakafrancis` |
| Login type | Local Ubuntu desktop |
| Authentication service | `gdm-password` |
| Local terminal | `/dev/tty1` |
| SSH activity | None found |
| Remote source IP addresses | None found |
| Invalid or unknown usernames | None found |
| Failed `sudo` attempts | None found |
| Account lockouts | None found |
| Accounts created or deleted | None found |
| Suspicious administrator commands | None found |
| Evidence-integrity result | `OK` |

## Normal vs. Suspicious Authentication Activity

| Indicator Reviewed | Activity Observed | Suspicious Activity That Would Require Investigation |
|---|---|---|
| Login location | Local desktop through `/dev/tty1` | Unexpected remote SSH connection |
| Username | Known user: `jakafrancis` | Invalid, unknown, or disabled username |
| Failed attempts | Four local failures | Large number of repeated or automated attempts |
| Successful login | Same local user later logged in | Successful remote login after repeated failures |
| Source IP address | No remote address present | Unknown or unauthorized external address |
| Administrator activity | Expected home-lab commands | Unfamiliar privileged commands or configuration changes |
| Account activity | No accounts created or deleted | Unexpected account creation or privilege increase |
| Final decision | Benign authentication errors | Possible brute force, compromise, or persistence |

## Analyst Assessment

The four authentication failures appeared to be normal local password-entry mistakes.

The strongest evidence was the use of `gdm-password` and `/dev/tty1`. These details connected the failures to the Ubuntu graphical login screen and the local computer instead of a remote SSH service.

The same known user later logged in successfully. I did not find suspicious source IP addresses, unknown usernames, unauthorized account changes, failed administrator access, or unfamiliar `sudo` commands.

Failed logins alone do not prove an attack. The source, login method, timing, username, volume, and activity following the login must also be reviewed before making an incident decision.

Based on the complete log evidence, no security incident was identified.

## Escalation Criteria

I would escalate the investigation if the log showed:

- A high number of repeated authentication failures
- Attempts involving several usernames
- SSH activity from an unfamiliar source IP address
- A successful remote login following repeated failures
- Login activity at an unexpected time
- Unauthorized `sudo` commands
- Creation of an unfamiliar user account
- An unexpected privilege increase
- Account lockouts affecting one or more users
- Evidence of persistence or changes made after a suspicious login

None of these conditions were identified in the log reviewed.

## Actions Taken

- Created an organized case workspace.
- Confirmed the Ubuntu authentication-log location.
- Preserved a copy of the log before analysis.
- Reviewed 305 authentication-log entries.
- Identified four failed and four successful local login events.
- Determined that the failures came from the local Ubuntu login screen.
- Checked for SSH activity, remote addresses, and unknown usernames.
- Reviewed administrator commands for suspicious activity.
- Checked for failed `sudo` attempts, lockouts, and account changes.
- Generated a SHA-256 hash for the preserved evidence.
- Verified that the evidence-integrity check returned `OK`.
- Documented the findings and final decision.
- Took no containment action because no malicious activity was identified.

## Final Disposition

| Closure Detail | Result |
|---|---|
| Case status | Closed |
| Severity | Informational |
| Activity classification | Benign local authentication failures |
| Remote attack identified | No |
| Unauthorized access identified | No |
| Account compromise identified | No |
| Malicious administrator activity identified | No |
| Containment required | No |
| Escalation required | No |
| Continued monitoring recommended | Yes |

## Case Closure Notes

I closed Case File 08 after reviewing the preserved Ubuntu authentication log and verifying the evidence with SHA-256.

The four failures came from the local Ubuntu desktop and were followed by successful logins from the same known user. I found no evidence of SSH activity, an external attacker, unauthorized access, account compromise, or malicious administrator activity.

This case demonstrates the importance of reviewing the full context around failed authentication events before deciding that an attack occurred.

The final classification was:

**Benign — Normal Local Authentication Errors**
