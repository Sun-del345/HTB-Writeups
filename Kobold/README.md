---
title: "Kobold"
platform: "Hack The Box"
type: "Machine Write-up"
tags:
  - cybersecurity
  - linux
  - MCP
  - nginx
  - docker
  - privatebin
  - privilege-escalation
---

# Kobold

> [!NOTE]
> This note is based on the supplied `Kobold_HTB_Writeup.md`, attack-chain diagram and screenshots. The target is an authorized Hack The Box-style lab.

## 1. Overview

**Target:** `kobold.htb`  
**Main components identified in the evidence:**

- MCPJam Inspector
- Nginx
- PrivateBin
- Docker
- `ben` user
- `operator` group
- `alice` / Docker group

### Attack-chain summary

```text
kobold.htb
    ↓
Virtual-host discovery
    ↓
mcp.kobold.htb
    ↓
MCPJam Inspector exposure
    ↓
Application-level command execution
    ↓
ben
    ↓
operator-group enumeration
    ↓
bin.kobold.htb
    ↓
PrivateBin
    ↓
Local-file inclusion / shared-volume chain
    ↓
Container compromise
    ↓
Docker / host privilege boundary
    ↓
root
```

![Kobold attack chain](images/01.png)

## 2. Virtual-Host Discovery

> **Why one IP can show different pages** — Several sites can share one address. The HTTP `Host` header tells the web server which site the browser requested. Different pages in the screenshots can therefore represent different sites on a single server. [Source: MDN: Host](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Host)

The supplied write-up shows virtual-host fuzzing against:

```text
https://kobold.htb
```

![Kobold screenshot](images/02.png)

![Kobold screenshot](images/03.png)

The discovered host was:

```text
mcp.kobold.htb
```

The host mapping was added locally so the virtual host could be accessed.

![Virtual-host discovery](images/02.png)

## 3. MCPJam Inspector

Opening the discovered virtual host exposed an MCPJam Inspector dashboard.

The supplied evidence shows the Inspector interface and its configuration workflow.

![MCPJam Inspector](images/04.png)

![Kobold screenshot](images/04.png)

![Kobold screenshot](images/05.png)

![Kobold screenshot](images/06.png)

The key security problem is that an exposed debugging/development interface can become a code-execution boundary if it is allowed to launch arbitrary local commands without authentication or validation.

## 4. Initial Access

The supplied write-up documents the command-execution path and a shell landing as the `ben` user.

Once access is obtained, basic identity and group enumeration are important:

```bash
id
cat /etc/passwd
cat /etc/group
```

![Kobold screenshot](images/07.png)

![Kobold screenshot](images/08.png)

The evidence shows that `ben` belongs to the `operator` group.

![Initial shell](images/07.png)

## 5. Internal Service Enumeration

The shell was used to inspect listening services:

```bash
ss -tlnp
```

![Kobold screenshot](images/09.png)

The supplied write-up identifies:

```text
127.0.0.1:8080
127.0.0.1:6274
```

The first service was associated with a Docker-backed PrivateBin deployment, while the second was associated with MCPJam Inspector.

![Listening services](images/09.png)

## 6. Nginx Virtual Host Discovery

Nginx configuration was inspected to identify internal applications.

The evidence reveals another virtual host:

```text
bin.kobold.htb
```

which proxies to the internal PrivateBin service.

![Nginx configuration](images/10.png)

![Kobold screenshot](images/10.png)

![Kobold screenshot](images/11.png)

## 7. PrivateBin

The supplied screenshots show the PrivateBin application.

![PrivateBin](images/11.png)

The supplied write-up identifies the installed version as:

```text
PrivateBin 2.0.2
```

The documented attack path combines a local-file-inclusion issue with a writable Docker bind-mounted directory.

## 8. Shared Volume and LFI Chain

The important architectural idea is:

```text
Host filesystem
      │
      │ writable by operator-group user
      ▼
Docker bind mount
      │
      ▼
PrivateBin container
      │
      │ unsafe file inclusion
      ▼
attacker-controlled PHP content
```

This is an example of why container boundaries are not absolute security boundaries when host paths are writable and exposed to a vulnerable application.

![PrivateBin/container evidence](images/12.png)

![Kobold screenshot](images/12.png)

![Kobold screenshot](images/13.png)

![Kobold screenshot](images/14.png)

![Kobold screenshot](images/15.png)

![Kobold screenshot](images/16.png)

![Kobold screenshot](images/17.png)

![Kobold screenshot](images/18.png)

![Kobold screenshot](images/19.png)

![Kobold screenshot](images/20.png)

## 9. Docker Privilege Boundary

The supplied evidence also shows Docker-related group information and local service enumeration.

A user in the Docker group may have extremely powerful capabilities because the Docker daemon is privileged.

The defensive takeaway is:

> Membership in `docker` should be treated as a privileged role, not as an ordinary application group.

## 10. User Flag / Root Evidence

The supplied screenshots include the final machine completion screen.

![Kobold solved](images/21.png)


## 11. Lessons Learned

- Do not expose debugging tools such as MCP inspectors to untrusted networks.
- Development utilities should be authenticated and bound to localhost unless external access is explicitly required.
- Audit Nginx virtual hosts to discover hidden internal applications.
- Docker bind mounts should be treated as security-sensitive host paths.
- The `docker` group can represent a host-level privilege boundary.
- Chained vulnerabilities can turn a low-privileged foothold into full host compromise.
