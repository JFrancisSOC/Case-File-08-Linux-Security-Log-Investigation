# Case File 08: Linux Security Log Investigation

## Overview

In this investigation, I reviewed an Ubuntu authentication log to identify failed login attempts, remote SSH activity, unknown users, account changes, and suspicious administrator commands.

## Objective

- Preserve a copy of the authentication log
- Search for failed and successful login activity
- Identify SSH or unknown-user activity
- Review administrator commands
- Verify evidence integrity with SHA-256
- Determine whether the activity was malicious

## Tools Used

- Ubuntu Linux
- Terminal
- `/var/log/auth.log`
- `grep`
- `wc`
- `sha256sum`

## Investigation Process

### 1. Created the Case Workspace

I created separate folders for evidence, screenshots, and investigation notes.

![Case File Workspace](01-case-file-workspace.png)

### 2. Confirmed the Authentication Log

I confirmed that Ubuntu was recording authentication activity in `/var/log/auth.log`.

![Authentication Log Confirmed](02-auth-log-confirmed.png)

### 3. Investigated Authentication Failures

I searched the preserved log for failed passwords, authentication failures, and invalid users.

The search identified four authentication failures for `jakafrancis`. The entries used `gdm-password` and `/dev/tty1`, showing that they were local Ubuntu desktop login attempts.

![Authentication Failures Found](03-authentication-failures-found.png)

### 4. Reviewed Successful Local Logins

I found four successful local desktop login sessions for the same user. These successful sign-ins followed the failed attempts.

![Successful Local Logins](04-successful-local-logins.png)

### 5. Reviewed Administrator Commands

I reviewed the commands executed with `sudo`. The commands matched expected lab activity, including Nessus administration and preservation of the authentication log.

No unfamiliar or unauthorized administrator commands were identified.

![Sudo Command Review](05-sudo-command-review.png)

### 6. Created an Evidence-Integrity Hash

I generated a SHA-256 hash for the preserved `auth.log` file and saved it as `auth.log.sha256`.

![Evidence Integrity Hash](06-evidence-integrity-hash.png)

### 7. Verified the Preserved Evidence

The evidence folder contained both the copied authentication log and its SHA-256 hash file.

![Preserved Evidence Files](07-preserved-evidence-files.png)

## Findings

- 305 authentication-log entries were reviewed
- Four failed local desktop login attempts were found
- Four successful local desktop logins were confirmed
- No SSH activity was found
- No invalid or unknown usernames were found
- No failed `sudo` password attempts were found
- No account lockouts were found
- No user accounts were created or deleted
- All administrator commands matched normal lab activity
- The evidence-integrity check returned `OK`

## Analysis

The failed authentications were associated with `gdm-password` on `/dev/tty1`, indicating local Ubuntu desktop login attempts rather than remote access.

The same account later logged in successfully. There were no source IP addresses, unknown usernames, SSH events, unauthorized account changes, or suspicious administrator commands.

## Conclusion

The four authentication failures were most likely caused by local password-entry mistakes. I found no evidence of a remote attack, unauthorized account access, or malicious administrator activity.

The activity was classified as:

**Benign — Normal User Authentication Errors**

## Skills Demonstrated

- Linux authentication-log analysis
- Command-line investigation with `grep`
- Failed-login triage
- SSH activity review
- Privileged-command analysis
- Evidence preservation
- SHA-256 integrity verification
- Incident classification and documentation
