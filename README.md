[README (1).md](https://github.com/user-attachments/files/36694494/README.1.md)
# Hybrid Identity Lab: Entra Cloud Sync, Conditional Access, and Intune

Extends my on-premises lab: **[home-lab-active-directory](https://github.com/Goldstring123/home-lab-active-directory)** (Windows Server 2022 domain `lab.local`, DC01, CLIENT01).

I synced four test users from that Active Directory domain to a Microsoft Entra ID trial tenant, licensed them through a group, protected them with a Conditional Access policy that requires MFA, and managed a Windows 11 VM with Intune.

> All accounts are fictional lab accounts in a 30-day trial tenant that was deleted after the project.

## Architecture

```
DC01 (lab.local) --> Entra Cloud Sync agent (gMSA) --> Entra ID tenant --> Intune --> CLIENT02 (Windows 11 VM)
```

## Summary

| Goal | What I did |
|---|---|
| Tenant, users, groups, licenses | Trial tenant, 4 synced users and 1 group, Entra ID P2 and Intune licenses assigned to the synced group |
| Hybrid sync (main part) | Entra Cloud Sync agent on DC01 using a gMSA, scoped to one AD group, password hash sync on |
| MFA and Conditional Access | CA001 requires MFA for the pilot group; built in report-only mode, then enforced |
| Intune | Entra-joined and enrolled a Windows 11 VM; compliance policy and a Settings catalog policy |

## Design decisions

- **Scoped sync by group, not by OU.** Moving users out of Sales, IT, and HR would have broken my Sales GPO and ticket workflows. I created `GG-EntraSync-Test` in a new `EntraSync` OU and synced only its four members: mlopez, jcarter (Sales), gkim (HR), dwhitfield (IT).
- **Left `@lab.local` UPNs alone.** `.local` can't be verified in Entra, so synced users sign in as `user@<tenant>.onmicrosoft.com`. My AD, GPOs, and PowerShell scripts were unchanged.
- **Least privilege.** A separate cloud-only `Sync Admin` account holds only the Hybrid Identity Administrator role.
- **Separate Windows 11 VM for Intune.** CLIENT01 is domain-joined, so I built CLIENT02 as a cloud-only, Entra-joined device.
- **Cost control.** Both trials had recurring billing turned off, checked right after sign-up.

## Baseline and trial setup

![AD baseline: lab.local users before any changes](Screenshotss/01-ad-baseline-users.png)
![Intune trial: recurring billing off](Screenshotss/02-billing-intune-trial-recurring-off.png)

## Hybrid sync with Entra Cloud Sync

The agent runs on DC01 under a group managed service account (this needed a KDS root key, which I created first). I set the scope before enabling anything, because the default is "All users and groups".

![Cloud Sync configuration healthy](Screenshotss/03-cloud-sync-configuration-healthy.png)
![Scope: only the selected group](Screenshotss/04-cloud-sync-scope-selected-group.png)
![Provisioning logs: four users, all Success](Screenshotss/05-provisioning-logs-success.png)
![Synced users in Entra ID](Screenshotss/06-entra-users-synced-4-users.png)

Password hash sync: Maria signs in to the cloud with her on-prem password.

![Cloud sign-in with on-prem password](Screenshotss/07-maria-cloud-signin-password-sync.png)

## Group-based licensing

![Licenses inherited from the synced group](Screenshotss/08-maria-licenses-inherited-from-group.png)

## MFA with Conditional Access

CA001 targets only the pilot group, so my admin accounts can't be locked out. I built it in report-only mode first, then enforced it.

![CA001 report-only result](Screenshotss/09-ca001-report-only-result.png)
![CA001 enforced: Success](Screenshotss/10-ca001-enforced-success.png)

## Intune

CLIENT02 was joined to Entra ID with a synced user and auto-enrolled in Intune.

![CLIENT02 managed by Intune](Screenshotss/11-client02-enrolled-managed-by-intune.png)

**Compliance policy** (minimum OS version). A device with no policy shows Compliant by default, so I proved the policy works by failing it on purpose and then restoring it.

![Policy fails on purpose: Not compliant](Screenshotss/12-compliance-policy-noncompliant.png)
![Setting restored: Compliant again](Screenshotss/12-compliance-compliant-again.png)

**Configuration policy** (Settings catalog): sets the Edge home page and Home button. This is the cloud counterpart of the GPO I applied to the Sales OU in my home lab. `edge://policy` shows the settings arriving from Intune:

![Edge policies delivered by Intune](Screenshotss/13-edge-policy-delivered-by-intune.png)

## Limitations

- 30-day trial tenant, deleted afterward.
- The agent runs on the domain controller. A dedicated server is better in production.
- No custom domain and no hybrid join (device sync needs Entra Connect Sync, which I did not use).
- BitLocker and TPM compliance checks skipped because they are unreliable in VirtualBox.
- On-demand provisioning kept timing out. I did not find the root cause; the regular sync cycle worked.
- The Edge Home button is a "recommended" setting, so a user could turn it off. The home page URL is mandatory.

## What went wrong and what I learned

See [problems-fixed.md](problems-fixed.md).
