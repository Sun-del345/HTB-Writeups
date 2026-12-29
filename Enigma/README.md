---
title: "Enigma"
platform: "Hack The Box"
type: "Machine Write-up"
tags:
  - cybersecurity
  - linux
  - nfs
  - web
  - opensTAManager
  - file-upload
  - privilege-escalation
---

# Enigma

> [!NOTE]
> This write-up is reconstructed from the supplied Enigma screenshots and `New_Employee_Access.pdf`. The evidence shows an NFS/web-application attack path.

## 1. Overview

**Target:** `enigma.htb`  
**Target IP shown in the evidence:** `10.129.22.151`  
**OS:** Ubuntu/Linux  
**Important services:** SSH, NFS, POP3S and a web application.

### Attack-chain summary

```text
Nmap
  ↓
NFS export discovery
  ↓
Mount /srv/nfs/onboarding
  ↓
New_Employee_Access.pdf
  ↓
Web / subdomain enumeration
  ↓
mail subdomain
  ↓
OpenSTAManager / file-upload functionality
  ↓
Application compromise
  ↓
Local credential/configuration enumeration
  ↓
Privilege escalation
```

## 2. Port Scanning

The supplied screenshot shows a service scan against:

```text
10.129.22.151
```

Important services include:

```text
22/tcp    SSH
111/tcp   rpcbind
2049/tcp  NFS
995/tcp   POP3S / Dovecot
```

![Nmap results](images/01.png)

The NFS service is particularly interesting because it may expose files before any authenticated web access is obtained.

## 3. NFS Enumeration

> **Export versus mount** — An export is a directory the NFS server makes available under a set of access rules. A mount is the client’s local view of that directory. The server path and the path shown beside the PDF can therefore differ. [Source: exports(5)](https://man7.org/linux/man-pages/man5/exports.5.html)

The screenshot shows:

```bash
showmount -e 10.129.22.151
```


![Enigma screenshot](images/02.png)

The export is:

```text
/srv/nfs/onboarding *
```

The export was mounted locally:

```bash
mkdir /tmp/enigma
sudo mount -t nfs 10.129.22.151:/srv/nfs/onboarding /tmp/enigma
ls -la /tmp/enigma
```

![Enigma screenshot](images/03.png)

![Enigma screenshot](images/04.png)

The mounted directory contained:

```text
New_Employee_Access.pdf
```

![NFS export and mounted file](images/02.png)

## 4. Information Disclosure Through the PDF

The PDF is part of the supplied machine folder and should be treated as an information-disclosure artifact.

The important lesson is that an NFS share exposed to `*` can become an unintended reconnaissance source.

> [!TIP]
> When an NFS export is readable without authentication, inspect filenames, metadata and document contents for hostnames, usernames, internal applications and credentials — but only in the authorized lab.

## 5. Virtual-Host Enumeration

The supplied screenshot shows virtual-host fuzzing against:

```text
FUZZ.enigma.htb
```

![Enigma screenshot](images/05.png)

The discovered host is:

```text
mail.enigma.htb
```

![Virtual-host discovery](images/05.png)

This illustrates why web enumeration should include both:

- directory discovery, and
- hostname / virtual-host discovery.

## 6. Application Discovery

The screenshots show an OpenSTAManager installation.

The local configuration file contains database configuration variables, including a local database host:

```text
$db_host = 'localhost';
```

![Enigma screenshot](images/06.png)

![Enigma screenshot](images/07.png)

![OpenSTAManager configuration](images/06.png)

The application was then investigated for file-upload behavior.

## 7. Malicious Archive / Upload Concept

One screenshot shows a crafted ZIP-generation script.

The conceptual issue is a filename-processing vulnerability where a specially constructed archive entry can influence server-side command processing.

The important security lesson is:

```text
User-controlled filename
        ↓
Unsafe shell / archive handling
        ↓
Unexpected command execution
```

![Archive-processing evidence](images/08.png)

![Enigma screenshot](images/08.png)

![Enigma screenshot](images/09.png)

![Enigma screenshot](images/10.png)

![Enigma screenshot](images/11.png)

The supplied evidence also shows troubleshooting around the local Python environment before the test could be continued.

## 8. Credential / Hash Processing

The screenshots show password-hash cracking activity using Hashcat.

```text
Hashcat mode: 3200
Algorithm: bcrypt
Wordlist: rockyou
```

![Enigma screenshot](images/12.png)

![Enigma screenshot](images/13.png)

![Hashcat evidence](images/12.png)

For a defender, this demonstrates why slow password hashes still need strong passwords: offline attacks become possible once hashes leak.

## 9. Privilege Escalation Evidence

The screenshots show a later-stage shell and a command injection/backdoor concept that creates a SUID copy of `/bin/bash`.

The security lesson is more important than the payload itself:

> Never allow application-controlled input to reach a privileged shell command without strict validation and safe process execution.

## 10. Lessons Learned

- NFS exports should be restricted to the minimum required clients.
- Internal documents can reveal useful infrastructure information.
- Virtual-host enumeration is important when several applications share one IP.
- File-upload functionality must never pass filenames directly to a shell.
- Database credentials should not be stored in web-accessible configuration files.
- Privileged service processes should run with the minimum required privileges.
