# Active Directory Administration and Security Home Lab

## Project overview

This project demonstrates the deployment, administration, and security of a Windows Active Directory environment in a virtual home lab. I built a domain, organized users and computers, implemented centralized policies and departmental access controls, and configured advanced security auditing. I then validated selected security events using Windows Event Viewer and PowerShell.

The goal was to gain practical experience with identity and access management, Windows system administration, least privilege, Group Policy, and the security telemetry that supports SOC operations.

## Lab environment

| Component | Configuration |
| --- | --- |
| Hypervisor | VMware Workstation Pro |
| Network | Private VMware NAT network |
| Domain | `homelab.test` (NetBIOS: `HOMELAB`) |
| DC01 | Windows Server 2025 Standard Evaluation (10.0.26100) |
| WIN11-ENDPOINT | Windows 11, domain-joined workstation |
| Server roles | Active Directory Domain Services, DNS, departmental SMB file services |
| Administration tools | Active Directory Users and Computers, DNS Manager, Group Policy Management, Event Viewer, PowerShell |

```mermaid
flowchart LR
    W["WIN11-ENDPOINT<br/>Windows 11 domain member"]
    D["DC01<br/>Windows Server 2025<br/>AD DS · DNS · SMB file services"]
    W <-->|"Domain authentication, DNS, GPOs and SMB"| D
```

**Role clarification:** DC01 performs both the domain controller and file server roles in this lab. References to file server activity therefore refer to DC01, not a third virtual machine. Combining these roles is a lab simplification, not a production architecture recommendation.

## 1. Domain infrastructure

I configured a static IPv4 address on DC01, installed Active Directory Domain Services, and promoted the server to establish the `homelab.test` domain. I configured and verified DNS resolution to support domain discovery and authentication.

The initial static IP verification captures the address used during the setup phase (`192.168.74.10`); it is not a record of the server's final DNS configuration.

**Evidence — DC01: Active Directory domain established**

![Active Directory domain created on DC01](screenshots/01-domain-infrastructure/05-Active-Directory-Domain-Created.png)

Additional evidence:
- [Static IP verification](screenshots/01-domain-infrastructure/02-DC01-Static-IP-Verification.png)
- [AD DS role installation](screenshots/01-domain-infrastructure/03-ADDS-Role-Installation.png)
- [DNS forward lookup zone](screenshots/01-domain-infrastructure/06-DNS-Forward-Lookup-Zone.png)
- [DNS resolution test](screenshots/01-domain-infrastructure/07-DNS-Resolution-Test.png)

## 2. Users, security groups, and organizational units

I structured Active Directory to represent a small organization with four departments.

```text
homelab.test
├── Domain Controllers
│   └── DC01
└── HomeLab
    ├── IT
    ├── HR
    ├── Finance
    ├── Security
    └── Workstations
        └── WIN11-ENDPOINT
```

| Department | Lab user | Departmental security group |
| --- | --- | --- |
| IT | John Smith | GG_IT |
| HR | Sarah Johnson | GG_HR |
| Finance | Michael Brown | GG_Finance |
| Security | David Wilson | GG_Security |

Organizational units (OUs) organize directory objects and provide a scope for Group Policy. Security groups allow permissions to be assigned to sets of users rather than to each individual account. The Domain Controllers OU is separate from the HomeLab OU.

**Evidence — DC01: OU structure**

![Active Directory organizational units](screenshots/02-users-groups-and-ous/08-Active-Directory-OU-Structure.png)

Additional evidence:
- [John Smith account properties](screenshots/02-users-groups-and-ous/09-AD-First-Employee-Account%20%282%29.png)
- [IT security group membership](screenshots/02-users-groups-and-ous/11-AD-IT-Security-Group-Membership.png)

## 3. Workstation integration

I configured the Windows 11 workstation to use the domain's DNS server, verified DNS and LDAP service discovery, joined the workstation to the domain, and moved its computer account into the Workstations OU.

I signed in as the IT domain user, John Smith (`HOMELAB\jsmith`), and verified the active identity, logon server, and departmental group membership. The workstation's domain secure channel was also verified with `Test-ComputerSecureChannel`, which returned `True`.

**Evidence — WIN11-ENDPOINT: successful domain user authentication**

![Domain user identity and IT group membership](screenshots/03-workstation-integration/22-Windows11-Domain-User-Authentication.png)

Additional evidence:
- [Workstation DNS verification](screenshots/03-workstation-integration/17-Windows11-AD-DNS-Verification.png)
- [Successful domain join](screenshots/03-workstation-integration/19-Windows11-Successful-Domain-Join.png)
- [Computer account assigned to Workstations OU — DC01](screenshots/03-workstation-integration/21-AD-Workstation-OU-Assignment.png)

## 4. Group Policy administration

I created and applied policies with different scopes for workstation security and HR user restrictions.

| Policy | Scope | Configuration and verification |
| --- | --- | --- |
| GPO_Workstation_Security | Workstations OU; computer policy | Machine inactivity limit of 600 seconds (10 minutes); verified applied policy and registry value |
| HR user restrictions GPO | HR OU; user policy | Prohibit access to Control Panel and PC settings; verified policy application and blocked access |

**Evidence — DC01: workstation inactivity policy**

![Machine inactivity limit configured through Group Policy](screenshots/04-group-policy/23-GPO-Machine-Inactivity-Limit.png)

**Evidence — WIN11-ENDPOINT: HR user access restriction**

![Control Panel access restricted for HR user](screenshots/04-group-policy/29-GPO-HR-Control-Panel-Access-Denied.png)

Additional evidence:
- [Workstation applied policy verification](screenshots/04-group-policy/24-GPO-Workstation-Policy-Verification.png)
- [Registry verification of 600-second inactivity limit (0x258)](screenshots/04-group-policy/26-GPO-Inactivity-Registry-Verification.png)
- [HR policy configuration — DC01](screenshots/04-group-policy/27-GPO-HR-Control-Panel-Restriction.png)
- [HR user policy verification — WIN11-ENDPOINT](screenshots/04-group-policy/28-GPO-HR-User-Policy-Verification.png)

## 5. File services and access control

Using DC01 as the departmental file server, I created IT, HR, Finance, and Security folders under `C:\Department Shares` and published them as SMB network shares.

| Share | Authorized departmental group |
| --- | --- |
| `\\DC01\IT` | GG_IT |
| `\\DC01\HR` | GG_HR |
| `\\DC01\Finance` | GG_Finance |
| `\\DC01\Security` | GG_Security |

I configured NTFS permissions and SMB share permissions using departmental security groups, retaining administrative access. For example, GG_IT received NTFS Modify access and SMB Change/Read permissions on the IT share. This implements group-based access control instead of granting all employees access to every folder.

**Evidence — DC01, file server role: IT NTFS permissions**

![IT folder NTFS permissions](screenshots/05-file-server-and-access-control/31-IT-Folder-NTFS-Permissions.png)

**Evidence — WIN11-ENDPOINT: cross-department access denied**

![IT user denied access to the HR share](screenshots/05-file-server-and-access-control/42-IT-User-HR-Access-Denied.png)

I tested authorized access to departmental shares and cross-department access restrictions. The representative evidence below documents IT access and IT-to-HR denial; the account attribution follows the documented test and screenshot filenames.

Additional evidence:
- [IT SMB share permissions — DC01](screenshots/05-file-server-and-access-control/35-IT-SMB-Share-Permissions.png)
- [Network share verification](screenshots/05-file-server-and-access-control/39-SMB-Network-Shares-Verification.png)
- [IT user authorized SMB access — WIN11-ENDPOINT](screenshots/05-file-server-and-access-control/40-IT-Authorized-SMB-Access.png)

## 6. Advanced security auditing

I created separate advanced audit GPOs to control which security-relevant activities Windows records in its Security event log:

- **DC - Advanced Audit Policy:** linked to the Domain Controllers OU.
- **Workstation - Advanced Audit Policy:** linked to the Workstations OU.

Both policies cover logon activity, account management, process creation, file system and share access, policy changes, sensitive privilege use, and selected system activity. DC01 additionally audits Kerberos authentication and ticket operations, computer account management, and directory service access and changes.

I verified that the GPOs were applied and that their settings were effective on the intended machines using:

```powershell
gpupdate /force
gpresult /r /scope computer
auditpol /get /category:*
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit" /v ProcessCreationIncludeCmdLine_Enabled
reg query "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v SCENoApplyLegacyAuditPolicy
```

Both registry values returned `0x1` on both machines, confirming command-line inclusion in process creation events and advanced audit subcategory policy precedence. Audit policy settings specify what may be logged; they do not alone guarantee that every possible event is generated or collected.

**Evidence — DC01: applied audit GPO**

![DC01 effective Group Policy results](screenshots/06-advanced-security-auditing/53-DC-Applied-GPO-Verification.png)

Additional evidence:
- [Domain controller effective audit policy](screenshots/06-advanced-security-auditing/51-DC-Advanced-Audit-Policies.png)
- [Workstation effective audit policy](screenshots/06-advanced-security-auditing/52-Workstation-Advanced-Audit-Policies.png)
- [Workstation applied audit GPO](screenshots/06-advanced-security-auditing/54-Workstation-Applied-GPO-Verification.png)

### File system auditing — DC01, file server role

I configured System Access Control Lists (SACLs) for all four departmental folders. The audit rules target Everyone for successful and failed selected write, deletion, permission-change, and ownership-change operations, with inheritance to subfolders and files. Routine reads were not selected.

A discretionary access control list (DACL) determines access permissions; a SACL determines which specified operations are audited. Configuring a SACL does not grant additional access.

Evidence:
- [Finance folder auditing configuration](screenshots/06-advanced-security-auditing/55-Finance-Folder-SACL-Configuration.png)
- [Departmental audit rule verification, part 1](screenshots/06-advanced-security-auditing/56-DC01-Departmental-SACL-Verification.png)
- [Departmental audit rule verification, part 2](screenshots/06-advanced-security-auditing/56-DC01-Departmental-SACL-Verification%202.png)

### Directory object auditing — DC01, domain controller role

I configured and verified a success-auditing SACL on the HomeLab OU for Everyone, covering child object creation/deletion, child listing, property writes, permission changes, and ownership changes, with inheritance to descendant objects.

**Evidence — DC01: directory object audit rule**

![HomeLab OU audit rule verification](screenshots/06-advanced-security-auditing/58-DC01-AD-Object-Auditing-Verification.png)

**Evidence note:** Screenshots 51 and 52 do not include a visible hostname; their machine attribution is based on the filenames, distinct effective audit settings, and accompanying named GPO verification on DC01 and WIN11-ENDPOINT (53 and 54). The departmental SACL screenshots (56) form a two-part record of the same DC01 file-server verification.

## 7. Windows security event validation

I performed controlled administrative activities to confirm that the configured auditing produced observable Windows security events. These tests were normal lab activities, not simulated attacks.

| Event ID | Source | Verified activity |
| --- | --- | --- |
| 4624 | WIN11-ENDPOINT | Successful interactive domain administrator logon |
| 4663 | DC01 — file server | Audited write access to a Finance test file |
| 5136 | DC01 — domain controller | Modification to an Active Directory user attribute |

### Event 4624 — successful logon

Using Event Viewer, I identified a successful sign-in by `HOMELAB\administrator` on WIN11-ENDPOINT. The event recorded Logon Type 2 (interactive), an elevated token, and the account and domain. This is evidence of a privileged interactive logon, not a failed logon or remote attack.

![Event 4624 on WIN11-ENDPOINT](screenshots/07-security-log-validation/59-WIN11-ENDPOINT-Successful-Domain-Logon.png)

### Event 4663 — file system access

On DC01, I created and wrote to `C:\Department Shares\Finance\AuditTest.txt`. The Security log recorded Event 4663 for `HOMELAB\Administrator`, the target file, the PowerShell process, and WriteData/AppendData access (mask `0x6`).

![Event 4663 with file path and write access on DC01](screenshots/07-security-log-validation/60-DC01-Finance-File-System-Audit-4663.png)

### Event 5136 — directory object modification

On DC01, I temporarily updated John Smith's description attribute with the value `Active Directory auditing validation test`. Event 5136 recorded the administrator account, target object's distinguished name, changed attribute, new value, and Value Added operation.

![Event 5136 showing the AD object modification on DC01](screenshots/07-security-log-validation/61-DC01-AD-Object-Modification-Audit-5136.png)

I removed the temporary file and cleared the test description after validation, then verified that both were restored to their original state.

## Troubleshooting and lessons learned

- **DNS and domain membership:** verified internal name resolution, external resolution and LDAP SRV records before relying on domain services.
- **Audit policy versus effective auditing:** checked Group Policy application and effective settings with `gpresult` and `auditpol`, rather than assuming configured policies had taken effect.
- **PowerShell audit rule configuration:** corrected a type mismatch when copying an audit rule collection; selected the individual audit rule, enabled terminating error handling, and independently verified the resulting rules.
- **Event validation:** an initial test did not return Event 4663. Writing to the test file and checking the Security log produced the expected evidence.
- **Access to security logs:** used authorized administrative access when the standard user could not read the Security log.

## Project outcome and scope

This lab established a functional Active Directory domain, a domain-joined workstation, centrally administered security policies, group-based departmental access controls, and verified local security logging.

The project builds practical skills relevant to IT support, Windows administration, identity and access management, and SOC log analysis.

A separate follow-up project will integrate DC01 with the existing Wazuh SIEM environment and verify log forwarding and collection. Wazuh agent deployment, centralized ingestion, attack simulations, and MITRE ATT&CK mapping are not part of this completed project.

## Evidence organization

The `screenshots/` directory contains 34 selected screenshots organized by the seven project stages above. The README embeds representative evidence and links to supporting screenshots without requiring readers to scroll through every image.
