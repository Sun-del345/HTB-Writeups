---
title: "HTB DarkTrust — From NemesIIS to SYSTEM"
platform: "Hack The Box"
os: "Windows Server 2025"
difficulty: "Medium"
status: "Retired machine walkthrough"
tags:
  - htb
  - windows
  - iis
  - aspnet
  - cve-2026-142748
  - cve-2026-88235
  - lateral-movement
  - privilege-escalation
  - godpotato
---

# HTB DarkTrust — From NemesIIS to SYSTEM

> [!warning] Scope
> This note is for the retired Hack The Box DarkTrust machine and other explicitly authorized lab environments. Do not test the techniques against systems without permission. The screenshots contain lab credentials and flag material; redact them before sharing this note publicly.

## 1. Executive summary

DarkTrust is a Windows machine where the initial foothold comes from **CVE-2026-142748 (NemesIIS)**, an unauthenticated IIS/ASP.NET remote-code-execution issue. The first shell runs as the low-privileged web account `darktrust\svc_web`.

The foothold is then used for host enumeration. The key lateral-movement finding is a WinSCP session saved in `WinSCP.ini`. Its password is obfuscated rather than protected by strong cryptography, so the stored session can be recovered and reused to log on over RDP as `sarah`.

The final escalation is a two-stage process:

1. **CVE-2026-88235 (TrustFall)** is used as a privileged file-copy primitive to place a DLL named `tzres.dll` in the WMI provider directory.
2. Running `systeminfo` causes the WMI provider process to load that DLL. The resulting callback runs as `NT AUTHORITY\NETWORK SERVICE`.
3. **GodPotato** then abuses the available impersonation privilege to start a process as `NT AUTHORITY\SYSTEM`.

The article also documents two unsuccessful escalation attempts and a separate post-root finding: a recovered ASP.NET `machineKey` can remain useful after the original NemesIIS flaw has been patched unless the key is rotated.

> [!important] A correction to the earlier draft
> The actual DarkTrust route in the linked walkthrough is **not** “NemesIIS → the WER TrustFall variant → SYSTEM”. The successful route is **NemesIIS → `svc_web` → WinSCP credentials → RDP as `sarah` → TrustFall/CBS file copy → `tzres.dll` loaded by WMI → `NETWORK SERVICE` → GodPotato → SYSTEM**. The ZIP contains a separate TrustFall implementation whose README describes a WER-based direct-to-SYSTEM route; the Medium article says that first implementation did not produce a shell on this target. The distinction matters.

## 2. Attack-chain map

```text
HTTPS / IIS
   |
   | CVE-2026-142748 — NemesIIS
   v
 darktrust\svc_web
   |
   | enumerate files and application configuration
   | recover saved WinSCP session for sarah
   v
 RDP: darktrust\sarah
   |
   | CVE-2026-88235 — CBS CopyData primitive
   | place tzres.dll under System32\wbem
   v
 systeminfo triggers WMI provider DLL load
   |
   v
 NT AUTHORITY\NETWORK SERVICE
   |
   | SeImpersonatePrivilege + GodPotato
   v
 NT AUTHORITY\SYSTEM
```

## 3. Reconnaissance

### 3.1 Port and service discovery

The scan identifies two important services:

| Port | Service | Why it matters |
|---|---|---|
| `443/tcp` | HTTPS, Microsoft IIS 10.0 | Main web application and the NemesIIS attack surface. |
| `3389/tcp` | Microsoft Terminal Services / RDP | A later interactive logon path after valid credentials are found. |

The web response identifies the page as **DarkTrust Advisory**. The TLS certificate uses the name `DarkTrust`, which is another useful clue when fingerprinting the host.

The article reports that RDP/NTLM information identifies the host as `DARKTRUST` and the Windows build family as `10.0.26100` (Windows Server 2025).

`nmap -sC -sV` is useful here because `-sC` runs the default discovery scripts and `-sV` attempts service-version detection. The output gives a prioritized attack surface; it does not prove that either service is exploitable.

![Nmap reconnaissance](images/01.png)

### 3.2 Web application

The browser screenshot shows the DarkTrust Advisory page. The page title and IIS fingerprint make the web service the best initial lead. The application does not need to expose a login form for an unauthenticated server-side vulnerability to be reachable.

![DarkTrust website](images/02.png)

## 4. Initial foothold — CVE-2026-142748 (NemesIIS)

### 4.1 What the CVE is

The supplied NemesIIS lab README describes CVE-2026-142748 as an unauthenticated remote-code-execution flaw in IIS when ASP.NET on the .NET Framework is enabled and the host has not received the applicable December 2026 cumulative update. The Medium walkthrough describes it as a pre-authentication ASP.NET runtime-compilation issue reachable through IIS.

The security impact is **remote code execution in the IIS worker process context**. It is not, by itself, administrator or SYSTEM access.

### 4.2 High-level explanation of the bug

The research material describes a chain involving ASP.NET's handling of a specially formed request path:

1. The request is routed through an ASP.NET path that uses a legacy path-resolution behavior.
2. IIS/ASP.NET reaches a framework page that is compiled dynamically.
3. Special encoded characters in the request path interfere with the generated source boundary used by the compiler.
4. Attacker-controlled content is interpreted in the runtime-compilation context.
5. The lab PoC uses that execution point to load a small .NET second-stage assembly into the IIS worker process memory.

The second stage connects back to the operator's lab listener and provides a command shell. The supplied lab README emphasizes that the assembly is loaded from bytes and is not written as a normal executable file to disk.

### 4.3 Why does the request return HTTP 500?

The walkthrough reports a `500 Internal Server Error` immediately before the reverse shell connects. In this specific exploit chain, code execution can occur during ASP.NET's dynamic-compilation process, after which normal request processing raises an error. The later `500` therefore does not necessarily undo the earlier side effect.

Do not treat an HTTP 500 alone as proof of exploitation. The stronger evidence is that the callback arrives and the shell reports the target's process identity.

### 4.4 Confirming the foothold

The Medium article reports the initial identity as:

```text
darktrust\svc_web
```

That is the identity used by the target web application. It is a low-privileged service account, not an administrator. The ZIP's isolated lab README separately records `iis apppool\defaultapppool` for its own test machines; that is a lab-configuration result, not the identity reported for the DarkTrust target. Always trust the identity observed on the actual target rather than assuming every IIS installation uses the same account.

The screenshot records the NemesIIS PoC reaching the host, receiving the HTTP 500 response, and opening a shell. The PoC help screenshot shows the tool's target, second-stage callback, and shell-listener roles.

![NemesIIS PoC help and lab setup](images/03.png)

![NemesIIS foothold](images/04.png)

## 5. Enumeration as `svc_web`

### 5.1 Check the security context

The first useful question after getting a shell is: **which account is executing my commands, and what can its token do?** The article uses `whoami /all` for this purpose.

The reported token has ordinary user and IIS-worker memberships, including `IIS_IUSRS` and the DefaultAppPool SID. Its privilege set is limited. This explains why remote code execution is not equivalent to full control of the machine.

### 5.2 Why writing a webshell failed

The author considered placing a persistent ASPX webshell in the IIS web root, but the attempt was denied by filesystem permissions. This is an important Windows lesson: an application can execute code from a directory without the application-pool identity having permission to create new files in that directory.

The distinction is:

- **Read/execute access:** enough for IIS to serve and run the existing application.
- **Write access:** a separate permission that determines whether the current identity can create or replace files.

The failed write is not a dead end in the overall box; it simply means the foothold must be used to find another route.

### 5.3 User flag

The first user flag is located on the `svc_web` desktop. The screenshot shows the user profile and the flag file. The flag value is intentionally not copied into this note.

![svc_web profile and user flag](images/05.png)

## 6. Inspecting `web.config` and the ASP.NET machine key

During application-directory enumeration, the walkthrough reads `web.config` and finds an explicitly configured `<machineKey>` element.

ASP.NET uses the machine key material for cryptographic operations such as:

- validating the integrity of ViewState data (the ViewState MAC);
- encrypting or validating certain authentication-related data, depending on the application configuration;
- protecting forms-authentication tickets when that authentication mechanism is enabled.

The important finding is that `svc_web` can read sensitive application configuration even though it cannot write into the web root. The actual key values are not reproduced here because they are secrets and should not be copied into notes that may later be published.

This discovery becomes relevant again in Section 11. Patching a software vulnerability does not automatically invalidate cryptographic material that an attacker already copied.

## 7. Lateral movement — WinSCP configuration to `sarah`

### 7.1 Find the saved session

The next useful finding is the presence of WinSCP under `Program Files`. The walkthrough inspects its `WinSCP.ini` configuration file and finds a saved session with:

- a remote host named `dc.darktrust.htb`;
- the username `sarah`;
- a stored password field.

WinSCP's saved-password format is reversible obfuscation, not a strong password-hashing or modern encryption scheme. In the walkthrough, a credential-recovery utility uses the saved session context to recover the password.

The key lesson is to inspect configuration files belonging to installed applications. They can contain reusable credentials, service endpoints, usernames, and other operational details that are not visible from the web application itself.

> [!warning] Credential hygiene
> The original screenshots show the recovered lab password and the RDP command. The secret is intentionally redacted from the prose here. Do not reuse it outside the HTB machine, and redact it from screenshots before publishing the write-up.

![WinSCP saved session](images/06.png)

![WinSCP credential-recovery result](images/07.png)

### 7.2 RDP as `sarah`

Because RDP was discovered during reconnaissance, the recovered session credential provides a route to a new Windows logon context. The article connects over RDP as `sarah`.

This is a meaningful transition rather than just a different shell prompt:

- the process identity changes from the web service account to `sarah`;
- the session is an interactive user logon;
- the interactive token becomes relevant to the TrustFall/CBS primitive discussed later.

The screenshot also shows FreeRDP warning about the server certificate. In a lab, a self-signed certificate may be expected, but certificate warnings should not be ignored on real systems: an unexpected certificate change can indicate a wrong endpoint or interception.

![RDP session as sarah](images/08.png)

### 7.3 Check the Windows build

Before selecting a local privilege-escalation path, the author checks the Windows release, current build, and update revision. This is important because CVE applicability is often build- and patch-level-specific.

The PowerShell query shown in the walkthrough reads the Windows version information from:

```powershell
HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion
```

The values of interest are `DisplayVersion`, `CurrentBuild`, and `UBR` (Update Build Revision). A vulnerability name alone is not enough to establish that the target is vulnerable.

## 8. Privilege-escalation attempts that did not work

The unsuccessful attempts are worth documenting because they show why a “potentially vulnerable” message is not the same as successful exploitation.

### 8.1 TrustFall attempt one

The author first tests a TrustFall implementation that uses the CBS/TrustedInstaller primitive and a Windows Error Reporting execution path. Its self-test reports that the machine may support the primitive, but the end-to-end run does not produce a shell.

The key distinction is between testing one part of an exploit and proving the complete chain:

- a self-test can show that a COM interface or file-copy primitive is reachable;
- the final payload stage may still fail because of build differences, service configuration, endpoint behavior, security controls, or assumptions made by that particular implementation.

The ZIP includes a `wa6n3r` TrustFall repository whose README documents a `phoneinfo.dll` plus Windows Error Reporting (`QueueReporting`) route. That is a separate implementation path from the successful `tzres.dll` route used in the DarkTrust article.

### 8.2 Metasploit local exploit suggester

The author next uses Metasploit's local exploit suggester as a broader check. It reports several candidates, but the listed results are not confirmed vertical privilege-escalation paths for this standard-user context.

Why the suggestions are misleading:

- UAC bypass modules commonly assume the current user already has an administrator token that is being restricted by UAC. That is not the same as turning a normal standard-user token into SYSTEM.
- Persistence checks may only prove that the current account can write to its own startup folder, registry area, or scheduled-task locations. Those permissions are often normal and do not imply elevated execution.
- A “potentially vulnerable” result is a lead to investigate, not a success result.

The author reports that these suggestions did not achieve elevated execution, so the search returns to the CVE-specific CBS path.

## 9. Successful local escalation stage — CVE-2026-88235 (TrustFall)

### 9.1 What the CVE is

CVE-2026-88235 is described in the supplied TrustFall documentation as a Windows Component-Based Servicing (CBS) **confused-deputy** vulnerability (CWE-441).

A confused deputy is a privileged component that is tricked into using its own authority on behalf of a less-privileged caller. The caller does not directly have permission to modify a protected operating-system directory; instead, a privileged servicing component performs a file operation using its own authority.

The TrustFall research describes an interactive user being able to activate a CBS servicing interface and influence an operation that is ultimately carried out by a privileged servicing worker. The exact implementation details differ between public PoCs, which is why the two TrustFall routes must not be treated as interchangeable.

### 9.2 The working route uses a DLL-load opportunity

The Medium walkthrough says a different TrustFall implementation is used for the successful path. Instead of asking the first WER-based variant to produce a SYSTEM shell directly, the working implementation uses the CBS file-copy primitive to place a DLL named `tzres.dll` in:

```text
C:\Windows\System32\wbem\
```

The uploaded screenshot shows the copy operation completing and the target file being present. The relevant conceptual result is that a standard interactive user has caused a privileged Windows servicing component to write into a protected directory.

![TrustFall CopyData stage and tzres.dll placement](images/09.png)

### 9.3 Why `systeminfo` triggers the DLL load

`systeminfo` queries Windows system information through system-management facilities, including WMI. The walkthrough explains that the time-zone information queried through WMI leads the WMI provider host (`WmiPrvSE.exe`) to load `tzres.dll` from the WMI provider directory.

The sequence is:

1. The user starts `systeminfo` as the trigger.
2. The request is serviced through WMI.
3. The WMI provider host loads the DLL from its provider directory.
4. Because the DLL at that location has been replaced/introduced by the earlier privileged copy, the provider host loads the lab payload.
5. The callback runs under the identity of the provider host rather than the identity of the `systeminfo` command that initiated the query.

That last point explains the surprising result: the callback identity is **`NT AUTHORITY\NETWORK SERVICE`**, not `sarah`.

The screenshot shows a `systeminfo` RPC error while the callback screenshot separately shows the resulting Network Service shell. In this situation, the visible RPC error does not by itself prove the DLL-load stage failed; the callback and its `whoami` result are the more useful evidence.

![Callback shell as NETWORK SERVICE](images/10.png)

### 9.4 Why this is still not SYSTEM

`NETWORK SERVICE` is a built-in Windows service identity with limited local permissions. It is not equivalent to SYSTEM. The successful DLL load has moved execution from the interactive user to a service identity, but one more privilege transition is required.

The walkthrough points out that the resulting token has `SeImpersonatePrivilege`. This privilege is relevant because some Windows services expose impersonation opportunities that can be abused by a process allowed to impersonate a client token.

## 10. Final escalation — GodPotato to SYSTEM

> **What SYSTEM means** — Windows displays the built-in LocalSystem service account as `NT AUTHORITY\SYSTEM`. Its extensive privileges apply to the local machine. On the network it represents the computer account, so this result alone says nothing about domain administrator membership. [Source: Microsoft: LocalSystem](https://learn.microsoft.com/en-us/windows/win32/services/localsystem-account)

### 10.1 Conceptual explanation

GodPotato belongs to the “potato” family of Windows local privilege-escalation techniques. At a high level, these techniques use a privileged Windows service and an impersonation-capable communication path to obtain or impersonate a more privileged token.

In this chain:

1. The starting process is running as `NETWORK SERVICE`.
2. Its token includes `SeImpersonatePrivilege`.
3. GodPotato interacts with Windows COM/RPC infrastructure and a named-pipe communication path.
4. The output shows the current identity as `NETWORK SERVICE`, then reports finding a SYSTEM token.
5. The process launched through the token is verified as `NT AUTHORITY\SYSTEM`.

The important proof is the final identity check, not merely the tool's status messages.

### 10.2 Evidence

The supplied screenshot records the `NETWORK SERVICE` starting context, a discovered `NT AUTHORITY\SYSTEM` impersonation token, and the final `whoami` output showing SYSTEM. This confirms the final privilege boundary was crossed.

![GodPotato SYSTEM token evidence](images/11.png)

### 10.3 Root flag

After confirming SYSTEM, the walkthrough reads the root flag from the Administrator desktop. The screenshot contains the proof output; the flag value is not copied into this note.

![Root flag proof](images/12.png)

## 11. Beyond root — the ASP.NET machine key

The article adds an important security lesson after the machine is already rooted: the `machineKey` recovered from `web.config` can outlive the original NemesIIS vulnerability.

### 11.1 Why the key matters

ASP.NET uses the machine key to validate and, where configured, encrypt application state such as ViewState and forms-authentication tickets. If an attacker copies the key material while they have access to `web.config`, applying the NemesIIS patch does not automatically make the copied key secret again.

The article describes two potential consequences:

- a forged ViewState value may be accepted by an application that has a vulnerable ViewState deserialization path and compatible configuration;
- forged forms-authentication tickets may be possible where the application uses forms authentication and relies on the compromised key.

These outcomes depend on the application's ASP.NET configuration and deserialization behavior. A stolen key should be treated as a compromised application secret, not as a harmless string.

### 11.2 How the walkthrough proves the key remains useful

The author reconstructs the relevant application configuration locally and obtains the page's `__VIEWSTATEGENERATOR` value. A ViewState tool then creates a value that is signed using the recovered key material. The value is submitted to the patched application.

The page returns a generic HTTP 500, so the response code is not a reliable execution indicator. Instead, the test uses an out-of-band HTTP request to a listener controlled by the tester. The listener receives a request from the target host. The server reports 404 because the requested test file does not exist, but the inbound request itself is the evidence that the command ran.

This demonstrates the difference between:

- patching the original request-parsing vulnerability; and
- revoking credentials or cryptographic material that may already have been stolen.

### 11.3 Incident-response lesson

If NemesIIS may have been exploited, patching alone is not sufficient. Defenders should also:

- rotate the ASP.NET machine key using a new, high-entropy value;
- invalidate existing authentication cookies/tickets where applicable;
- review ViewState configuration and remove unsafe deserialization behavior;
- rotate any credentials exposed through application configuration;
- review IIS logs, process telemetry, and outbound connections for evidence of prior execution.

Do not reuse the actual machine-key values from the screenshot or article in another environment.

## 12. CVE comparison

| Property | CVE-2026-142748 — NemesIIS | CVE-2026-88235 — TrustFall |
|---|---|---|
| Component | IIS / ASP.NET on .NET Framework | Windows Component-Based Servicing (CBS) |
| Vulnerability class | Unauthenticated remote code execution | Local privilege escalation / confused deputy |
| Starting requirement | Reachable vulnerable IIS endpoint | Suitable local interactive user context on an affected build |
| First meaningful result | Code execution as the IIS application identity | Privileged file operation through the servicing component |
| DarkTrust chain result | `darktrust\svc_web` | Enables the `tzres.dll` placement stage |
| Final execution identity from that stage | Not SYSTEM | `NETWORK SERVICE` after WMI loads the DLL |
| Next step | Find a stronger local account/context | GodPotato uses impersonation to reach SYSTEM |
| Remediation theme | Apply the relevant cumulative update; investigate compromise | Apply the relevant servicing update; monitor privileged file operations |

## 13. Defensive lessons and detection ideas

### NemesIIS / IIS

- Apply the Microsoft update that addresses CVE-2026-142748.
- Treat unexpected IIS worker-process outbound connections as suspicious.
- Review unusual requests to ASP.NET endpoints and unexpected runtime compilation behavior.
- Limit the permissions of application-pool identities; do not grant web workers unnecessary write access.
- If compromise is suspected, inspect `web.config` access and rotate machine keys and exposed credentials.

### WinSCP / credential storage

- Avoid storing reusable passwords in application configuration files where possible.
- Use unique credentials for SFTP/remote sessions; do not reuse passwords across services.
- Restrict access to configuration files and rotate any password recovered from them.
- Avoid passing passwords directly on command lines because process listings and shell history may expose them.

### TrustFall / CBS / WMI / GodPotato

- Install the applicable Windows servicing updates.
- Investigate unexpected writes by servicing processes into protected directories.
- Alert on unexpected `tzres.dll` appearing under `C:\Windows\System32\wbem` and verify file signature and provenance.
- Monitor unusual DLL loads by `WmiPrvSE.exe` and unexpected child processes from service hosts.
- Monitor use of impersonation privileges and suspicious named-pipe/COM/RPC activity.
- Correlate the servicing file write, WMI trigger, Network Service process, and token impersonation activity rather than treating each event in isolation.

## 14. Common mistakes and what they teach

| Mistake / dead end | Why it did not solve the box | Lesson |
|---|---|---|
| Assuming RCE means admin | NemesIIS executes in the web account's context | Always verify `whoami` and token privileges. |
| Writing an ASPX webshell to the web root | `svc_web` did not have directory write permission | Read/execute access and write access are separate. |
| Treating a `500` response as automatic failure | The exploit side effect can happen before ASP.NET returns the error | Verify the callback and process identity. |
| TrustFall self-test says “potentially vulnerable” | A primitive test is not proof that the full execution route works | Validate every stage independently. |
| Relying on local exploit suggester output | UAC bypass and persistence findings may not be standard-user-to-SYSTEM escalations | Understand module preconditions before running them. |
| Stopping at `NETWORK SERVICE` | It is not SYSTEM | Identify the privileges available in the new token and validate the next boundary. |
| Patching NemesIIS without rotating `machineKey` | A copied cryptographic key can remain valid after patching | Patch, rotate secrets, invalidate sessions, and investigate. |

## 15. Screenshot index

All twelve screenshots from the supplied ZIP are included under `Assets/` and are embedded above in the relevant stages.

| Screenshot | What it documents |
|---|---|
| `01_nmap_recon.png` | Open ports and IIS/RDP fingerprinting |
| `02_nemesiis_poc_repository.png` | NemesIIS lab repository and tool help |
| `03_darktrust_website.png` | DarkTrust Advisory website |
| `04_nemesiis_initial_foothold.png` | RCE request result and first shell |
| `05_svc_web_user_flag.png` | `svc_web` profile and user flag location |
| `06_winscp_ini.png` | Saved WinSCP session details |
| `07_winscp_credential_recovery.png` | Credential-recovery tool output |
| `08_rdp_as_sarah.png` | RDP connection as `sarah` |
| `09_trustfall_copydata_tzres.png` | CBS CopyData primitive and DLL placement |
| `10_network_service_shell.png` | Callback as `NT AUTHORITY\NETWORK SERVICE` |
| `11_godpotato_system.png` | SYSTEM token discovery and identity verification |
| `12_root_flag.png` | Root flag proof |

## 16. References

### Main walkthrough

- [HTB DarkTrust: From NemesIIS to SYSTEM — and a Patch-Proof Key](https://medium.com/@supermeisty/htb-darktrust-from-nemesiis-to-system-and-a-patch-proof-key-8333205a898b) — SuperMeisty, 13 December 2026. This is the source for the target-specific attack sequence, the failed attempts, and the machine-key follow-up.

### Research and files supplied with the lab archive

- `CVE-2026-142748-htb-lab/README.md` — NemesIIS behavior, PoC design, constraints, and lab validation results.
- `CVE-2026-142748-htb-lab/LAB.md` — isolated Windows lab configuration and patch-validation notes.
- `CVE-2026-88235/README.md` — the bundled WER-based TrustFall implementation and affected-build notes.
- `CVE-2026-88235/docs/ARCHITECTURE.md` — CBS servicing architecture and confused-deputy explanation.
- `CVE-2026-88235/docs/DETECTION.md` — detection ideas and hardening guidance.

### Public research projects cited by the walkthrough/materials

- [NemesIIS lab PoC](https://github.com/dinosn/CVE-2026-142748-htb-lab)
- [TrustFall research — CBS/CVE-2026-88235](https://github.com/crisprss/CVE-2026-88235)
- [Bundled TrustFall variant in the supplied archive](https://github.com/wa6n3r/CVE-2026-88235)
- [GodPotato](https://github.com/BeichenDream/GodPotato)
- [WinSCP password extractor](https://github.com/anoopengineer/winscppasswd)
- [ViewState tool referenced by the article](https://github.com/0xacb/viewgen)

---

## 17. Quick revision

- **NemesIIS / CVE-2026-142748:** unauthenticated IIS/ASP.NET RCE → `darktrust\svc_web`.
- **Credential discovery:** WinSCP saved session → `sarah` credentials → interactive RDP session.
- **TrustFall / CVE-2026-88235:** CBS privileged file copy → `tzres.dll` under the WMI provider directory.
- **DLL load trigger:** `systeminfo` → WMI provider process → `NETWORK SERVICE`.
- **Final escalation:** GodPotato → `NT AUTHORITY\SYSTEM`.
- **Post-root lesson:** rotate ASP.NET `machineKey` after suspected compromise; patching alone does not revoke a stolen key.
