# Problems I fixed and what I learned

## 1. DC01's second network card polluted lab DNS
To let the sync agent reach Microsoft, I added a NAT adapter to DC01. It registered its NAT address (`10.0.3.15`) and an IPv6 address in `lab.local` DNS, and the records came back after I deleted them.

**Fix:** turned off DNS registration on the NAT adapter, restricted the DNS server's listen address to the lab address, deleted the stray records, re-registered, and verified after a reboot. DC01 still resolved Microsoft names.

**Lesson:** a multi-homed domain controller publishes every address unless you stop it, and a restart is the real test.

![NAT address showing up in lab DNS](problems/p1-dns-nat-address-in-lab-dns.png)

## 2. Agent registration and on-demand provisioning timed out
Registration failed with a time-out. I checked services, proxy, ports 80 and 443, the clock, and the agent trace log. Retrying registration worked and the regular sync ran. On-demand provisioning kept timing out, and I did not find the root cause.

**Lesson:** read the logs, and be honest about what stays unexplained.

![Agent registration timeout](problems/p2-agent-registration-timeout.png)

## 3. The Intune trial tenant was Entra ID Free
Conditional Access needs Entra ID P1 or higher. I activated an Entra ID P2 trial and checked that recurring billing was off on both trials.

**Lesson:** check what a license actually includes before building on it.

## 4. Wrong enrollment dialog and a typo
I used the "enroll only" dialog (it asks for an MDM server URL) and mistyped the tenant name. The correct path was "Join this device to Microsoft Entra ID".

## 5. Compliance policy assigned under "Excluded groups"
Intune refused with "at least one group must be included". I moved the group to Included.

## 6. A device with no compliance policy shows Compliant
So I proved the policy works by failing it on purpose (raised the minimum OS version), then restoring it.

## 7. `.local` and password sync
`.local` can't be verified in Entra, so synced users get `.onmicrosoft.com` sign-in names. I reset a password in AD and confirmed the new one worked in the cloud.
