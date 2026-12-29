---
title: "CCTV"
platform: "Hack The Box"
type: "Machine Write-up"
tags:
  - cybersecurity
  - linux
  - motioneEye
  - ZoneMinder
  - enumeration
  - privilege-escalation
---

# CCTV

> [!NOTE]
> This write-up is reconstructed from the screenshots and the PoC documentation supplied in the `CCTV` folder. Use these techniques only in an authorized lab.

## 1. Overview

**Target:** `cctv.htb`  
**Target IP shown in the evidence:** `10.129.244.156`  
**OS:** Ubuntu 24.04  
**Main application:** motionEye / CCTV management stack  
**Key vulnerability:** CVE-2025-60787 — authenticated RCE in motionEye.

### Attack-chain summary

```text
Nmap
  ↓
HTTP CCTV application
  ↓
Credential / application enumeration
  ↓
motionEye account
  ↓
Authenticated motionEye RCE
  ↓
SSH / local access as mark
  ↓
Service and configuration enumeration
  ↓
motionEye service running as root
  ↓
Root access
```

## 2. Reconnaissance

The supplied screenshot shows:

```bash
nmap -sCV 10.129.244.156 -p22,80
```

![CCTV screenshot](images/01.png)

![CCTV screenshot](images/02.png)

Important results:

```text
22/tcp  open  ssh   OpenSSH 9.6p1 Ubuntu
80/tcp  open  http  Apache httpd 2.4.58
```

The web title is:

```text
SecureVision CCTV & Security Solutions
```


## 3. Web Application Enumeration

The web interface exposes a CCTV/security application. The screenshots show both the public SecureVision page and the ZoneMinder/motionEye-style management interface.

![SecureVision web application](images/03.png)

![ZoneMinder login](images/04.png)

The supplied evidence also shows a camera-management interface.

![Camera-management interface](images/05.png)

![CCTV screenshot](images/06.png)

![CCTV screenshot](images/04.png)

![CCTV screenshot](images/05.png)

![CCTV screenshot](images/07.png)

![CCTV screenshot](images/08.png)

## 4. Credential Evidence

> **What the login screens show** — A login screen identifies the application asking for credentials. A camera dashboard shows what a particular session can see. Neither screenshot alone establishes which operating-system account runs the camera service. [Source: NIST](https://csrc.nist.gov/glossary/term/authorization)

The folder contains evidence of password-hash processing. The screenshot shows three bcrypt hashes being loaded into Hashcat.

```text
Loaded 3 password hashes with 3 different salts
bcrypt [Blowfish 32/64 X3]
```

![CCTV screenshot](images/09.png)

![Password-hash evidence](images/09.png)

The important defensive lesson is that password hashes should never be exposed to an attacker in the first place. Strong, unique passwords and secure password-storage configuration reduce the impact of a database compromise.

## 5. motionEye Version

The browser evidence identifies:

```text
motionEye Version: 0.43.1b4
OS Version: Ubuntu 24.04
```

![CCTV screenshot](images/10.png)

![CCTV screenshot](images/11.png)

![motionEye version](images/10.png)

The supplied PoC README identifies **CVE-2025-60787** as an authenticated RCE affecting motionEye versions through `0.43.1b4`.

### Vulnerability concept

The vulnerability is important because an authenticated user can reach functionality that results in server-side command execution.

For this machine note, the exact exploit payload is intentionally not reproduced; the supplied PoC remains in the original evidence archive.

## 6. Local Enumeration

The screenshots show an SSH session as the `mark` account.

```bash
ls -la
```

and inspection of the motionEye service:

```bash
cat /etc/systemd/system/motioneye.service
```

![CCTV screenshot](images/12.png)

The service configuration indicates that the motionEye server is executed as:

```text
User=root
```

![motionEye service configuration](images/12.png)

This is a critical privilege boundary: compromise of a service running as root can directly become full system compromise.

## 7. Local Network Services

The supplied evidence also shows local services listening on loopback addresses.

```bash
netstat -antup
```

![CCTV screenshot](images/13.png)

Among the services visible in the screenshot are local motion/camera-related ports, including `8765` and `8554`.

![Local services](images/13.png)

An SSH local port-forward was then used to access the locally bound service:

```bash
ssh -L 8765:127.0.0.1:8765 mark@cctv.htb
```

![CCTV screenshot](images/14.png)

![CCTV screenshot](images/15.png)

![SSH tunnel](images/14.png)

## 8. Root Evidence

The final screenshots show access to the root account and the root flag.

```bash
cd /etc/motioneye
ls

cd
ls
cat root.txt
```

![CCTV screenshot](images/16.png)

![CCTV screenshot](images/03.png)

![Root filesystem](images/16.png)

## 9. Lessons Learned

- Always identify exact application versions.
- An authenticated application vulnerability can still be critical when authentication is weak or credentials are exposed elsewhere.
- Services running as root dramatically increase the impact of application compromise.
- Loopback-only services should still be reviewed because an attacker with local access may reach them through tunnelling.
- Keep security-camera software isolated and patched.
