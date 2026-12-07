# TBMC DEV — SSH host key verification

**Commission:** 08 — DEV remote deployment  
**Evidence date:** December 7, 2026

## Extracted from screenshot

| Field | Value |
|---|---|
| Windows hostname | `tp-cloud-ign03-` |
| Shell | Windows PowerShell 5.1 (Administrator) |
| Key algorithm | ED25519 |
| Key size | 256 bits |
| SHA-256 fingerprint | `SHA256:Yrfd20oicSJPKKa9ZlBdZpVguQqgylvN9LdE2RcI8N4` |
| Key comment | `system@WIN-UAAKQ4CKMSM` |
| Public key file | `C:\ProgramData\ssh\ssh_host_ed25519_key.pub` |

## Original commands and output

```powershell
hostname
ssh-keygen -lf "$env:ProgramData\ssh\ssh_host_ed25519_key.pub"
```

```text
tp-cloud-ign03-
256 SHA256:Yrfd20oicSJPKKa9ZlBdZpVguQqgylvN9LdE2RcI8N4 system@WIN-UAAKQ4CKMSM (ED25519)
```

## Commission 08 connection context

The following details were supplied earlier in the conversation, not shown in the screenshot.

- Azure VM name: `tp-cloud-ign03-vm`
- DEV IP: `10.1.0.133`
- SSH port: `22`
- SSH username: `dev-tpignclouduser`
- Deployment source: `TP-IGN01` (`172.16.81.201`)

From TP-IGN01:

```powershell
Test-NetConnection 10.1.0.133 -Port 22
ssh -o HostKeyAlgorithms=ssh-ed25519 -l dev-tpignclouduser 10.1.0.133
```

Verify the offered ED25519 host-key fingerprint against the value obtained directly from the trusted DEV RDP session. Do not accept a mismatch or disable host-key checking. The fingerprint above was transcribed from a screenshot; confirm it directly before trusting the key.

The screenshot demonstrates that the public host key exists and its fingerprint can be displayed. It does not establish remote TCP connectivity, SSH authentication, or remote administrative privileges.

No passwords or private keys are included.
