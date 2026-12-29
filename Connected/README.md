---
title: "Connected"
platform: "Hack The Box"
type: "Machine Write-up"
tags:
  - cybersecurity
  - linux
  - freepbx
  - asterisk
  - command-injection
  - cron
  - privilege-escalation
---

# Connected

> [!NOTE]
> This note is based on the supplied screenshots and the `CVE-2025-57819` detection artifact README in the machine folder. Use only in an authorized lab.

## 1. Overview

**Application:** FreePBX / Asterisk  
**Core vulnerability:** CVE-2025-57819  
**Theme:** pre-authentication web compromise followed by local privilege escalation.

### Attack-chain summary

```text
FreePBX exposed
      ↓
CVE-2025-57819
      ↓
Web/application compromise
      ↓
Local shell
      ↓
Enumerate Asterisk + incron
      ↓
Writable monitored path
      ↓
Privileged helper executes
      ↓
Root
```

## 2. Web Reconnaissance

The screenshots show a FreePBX/Sangoma-style web interface.

![FreePBX web interface](images/01.png)

![Connected screenshot](images/02.png)

![Connected screenshot](images/01.png)

![Connected screenshot](images/03.png)

![Connected screenshot](images/04.png)

The supplied README identifies the target issue as:

```text
CVE-2025-57819
FreePBX Pre-Auth RCE
```

Affected versions listed in the supplied documentation are:

```text
< 15.0.66
< 16.0.89
< 17.0.3
```

## 3. Understanding the Vulnerability

The supplied detection artifact describes a vulnerability chain involving authentication bypass and SQL injection that can lead to remote code execution.

For defensive documentation, the important point is:

```text
Unauthenticated request
        ↓
Authentication / authorization weakness
        ↓
Database manipulation
        ↓
Code execution
```

The supplied PoC is designed as a **detection artifact generator**, meaning it attempts to leave observable evidence of vulnerability rather than being treated as a stealth implant.

## 4. Post-Compromise Enumeration

The screenshots show a root shell on the target and investigation of `/etc/incron.d/*`.

The important configuration pattern is:

```text
/var/spool/asterisk/sysadmin/...  CLOSE_WRITE  /usr/sbin/sysadmin_...
```

and similar entries.

![incron configuration](images/05.png)

![Connected screenshot](images/05.png)

![Connected screenshot](images/06.png)

![Connected screenshot](images/07.png)

![Connected screenshot](images/08.png)

This is a powerful escalation primitive because **incron watches filesystem events**. If a privileged process executes a command after a file is created or modified, write access to the watched path must be considered carefully.

## 5. Why incron Matters

> **What starts the job?** — A traditional cron entry specifies a time. An incron entry specifies a filesystem path, an event and a command. A configuration screenshot describes when a job should run; a separate execution record would show whether it actually ran. [Source: incrontab(5)](https://manpages.debian.org/bookworm/incron/incrontab.5.en.html)

The relevant model is:

```text
Attacker-controlled write
        ↓
CLOSE_WRITE event
        ↓
incron
        ↓
root-owned helper
        ↓
privileged action
```

The key security question is therefore:

> Can an unprivileged user modify a file that a root incron rule monitors?

If the answer is yes, the configuration may provide a privilege-escalation path.

## 6. Root Evidence

The supplied screenshot shows the final root shell and the presence of:

```text
/root/root.txt
```

![Root shell](images/09.png)

![Connected screenshot](images/09.png)

## 7. Lessons Learned

- Patch exposed PBX systems quickly because telephony infrastructure is highly sensitive.
- Separate web-application privileges from operating-system privileges.
- Audit `incron` rules for writable paths.
- A privileged automation rule is only safe when both the executable and the trigger path are protected.
- Monitor unexpected modifications in `/var/spool/asterisk` and related automation directories.
