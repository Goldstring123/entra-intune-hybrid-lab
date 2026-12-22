[README.md](https://github.com/user-attachments/files/36693686/README.md)
# entra-intune-hybrid-lab# Hybrid Identity Lab: Entra Cloud Sync, Conditional Access, and Intune

Extends my on-premises lab: **[home-lab-active-directory](https://github.com/Goldstring123/home-lab-active-directory)** (Windows Server 2022 domain `lab.local`, DC01, CLIENT01).

I synced four test users from that Active Directory domain to a Microsoft Entra ID trial tenant, licensed them through a group, protected them with a Conditional Access policy that requires MFA, and managed a Windows 11 VM with Intune.

> All accounts are fictional lab accounts in a 30-day trial tenant that was deleted after the project.

## Architecture

```
DC01 (lab.local) --> Entra Cloud Sync agent (gMSA) --> Entra ID tenant --> Intune --> CLIENT02 (Windows 11 VM)
```

## Summary

| Goal | What I did | Screenshots |
|---|---|---|
| Tenant, users, groups, licenses | Created a trial tenant, synced 4 users and 1 group, assigned Entra ID P2 and Intune licenses to the synced group | 02, 05, 06, 08 |
| Hybrid sync (main part) | Entra Cloud Sync agent on DC01 using a gMSA, scoped to one AD group, password hash sync on | 03, 04, 05, 07 |
| MFA and Conditional Access | CA001 requires MFA for the pilot group; created in report-only mode, then enforced | 09, 10 |
| Intune | Entra-joined and enrolled a Windows 11 VM; compliance policy and a Settings catalog policy | 11, 12, 13 |

## Design decisions

- **Scoped sync by group, not by OU.** Moving users out of Sales, IT, and HR would have broken my Sales GPO and ticket workflows. I created `GG-EntraSync-Test` in a new `EntraSync` OU and synced only its four members: mlopez, jcarter (Sales), gkim (HR), dwhitfield (IT).
- **Left `@lab.local` UPNs alone.** `.local` can't be verified in Entra, so synced users sign in as `user@<tenant>.onmicrosoft.com`. My AD, GPOs, and PowerShell scripts were unchanged.
- **Least privilege.** A separate cloud-only `Sync Admin` account holds only the Hybrid Identity Administrator role. The Global Administrator account is not used for the agent.
- **Separate Windows 11 VM for Intune.** CLIENT01 is domain-joined, so I built CLIENT02 as a cloud-only, Entra-joined device.
- **Cost control.** Both trials had recurring billing turned off, checked right after sign-up.

## 1. Baseline and trial setup

![AD baseline](screenshots/01-ad-baseline-users.png)
![Intune trial billing](screenshots/02-billing-intune-trial-recurring-off.png)
![Entra P2 trial billing](screenshots/02-billing-entra-p2-trial-recurring-off.png)

## 2. Hybrid sync with Entra Cloud Sync

The agent runs on DC01 and uses a group managed service account (this needed a KDS root key, which I created first).

![gMSA](screenshots/03-cloud-sync-agent-gmsa-service-account.png)
![Connect AD](screenshots/03-cloud-sync-agent-connect-active-directory.png)
![Healthy](screenshots/03-cloud-sync-configuration-healthy.png)

I checked the scope before enabling anything, because the default is "All users and groups".

![Disabled before enable](screenshots/04-cloud-sync-config-before-enable.png)
![Scope: selected group](screenshots/04-cloud-sync-scope-selected-group.png)

Results: four users and the group, all Success.

![Provisioning logs](screenshots/05-provisioning-logs-success.png)
![Provisioning steps](screenshots/05-provisioning-log-steps-in-scope.png)
![UPN sent from AD](screenshots/05-provisioning-upn-sent-as-lab-local.png)
![Synced users](screenshots/06-entra-users-synced-4-users.png)
![Synced group](screenshots/06-entra-group-members-synced.png)

Password hash sync: Maria signs in to the cloud with her on-prem password.

![Cloud sign-in](screenshots/07-maria-cloud-signin-password-sync.png)

## 3. Group-based licensing

![Licenses inherited from group](screenshots/08-maria-licenses-inherited-from-group.png)

## 4. MFA with Conditional Access

CA001 targets only the pilot group, so my admin accounts can't be locked out. I built it in report-only mode first, then enforced it.

![Report-only list](screenshots/09-ca001-policy-list-report-only.png)
![Report-only result](screenshots/09-ca001-report-only-result.png)
![Security defaults vs Conditional Access](screenshots/09-security-defaults-replaced-by-ca.png)
![Enforced: Success](screenshots/10-ca001-enforced-success.png)
![MFA satisfied](screenshots/10-ca001-mfa-requirement-satisfied.png)

## 5. Intune

CLIENT02 was joined to Entra ID with a synced user and auto-enrolled in Intune.

![Enrolled](screenshots/11-client02-enrolled-managed-by-intune.png)
![Managed, sync OK](screenshots/11-client02-managed-sync-successful.png)

**Compliance policy** (minimum OS version). A device with no policy shows Compliant by default, so I proved the policy works by failing it on purpose and then restoring it.

![Compliant](screenshots/12-compliance-both-policies-compliant.png)
![Assignment](screenshots/12-compliance-policy-assigned-to-group.png)
![Not compliant](screenshots/12-compliance-policy-noncompliant.png)
![Failing setting](screenshots/12-compliance-setting-noncompliant.png)
![Compliant again](screenshots/12-compliance-compliant-again.png)

**Configuration policy** (Settings catalog): sets the Edge home page and Home button. This is the cloud counterpart of the GPO I applied to the Sales OU in my home lab.

![Succeeded](screenshots/13-config-policy-succeeded.png)
![edge://policy](screenshots/13-edge-policy-delivered-by-intune.png)
![Home button](screenshots/13-edge-home-button-visible.png)

## Limitations

- 30-day trial tenant, deleted afterward.
- The agent runs on the domain controller. A dedicated server is better in production.
- No custom domain and no hybrid join (device sync needs Entra Connect Sync, which I did not use).
- BitLocker and TPM compliance checks skipped because they are unreliable in VirtualBox.
- On-demand provisioning kept timing out. I did not find the root cause; the regular sync cycle worked.
- The Edge Home button is a "recommended" setting, so a user could turn it off. The home page URL is mandatory.

## What went wrong and what I learned

See [problems-fixed.md](problems-fixed.md).
