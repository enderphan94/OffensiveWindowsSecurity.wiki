# What is unconstrained delegation and its security risks?
Delegation (aka impersonation or Kerberos double-hop) is the act of an application or service getting Kerberos tickets to gain access to resources on a remote machine on behalf of a different user. The identity that is trusted for that delegation is the service account that is running the application. In a typical scenario, the impersonating account would be a service account assigned to a web application or the computer account of a web server. The impersonated account would be a user account requiring access to resources (e.g. data in an SQL database) via a web application. In this scenario, SQL server would be accessed by the impersonating (service account) account, however access would be under the context of the impersonated (user) account.

![Alt text](https://github.com/enderphan94/OffensiveWindowsSecurity/blob/master/images/Untitled%20Diagram.png)

Unconstrained Kerberos delegation gives a service to the ability impersonate you to any other service it likes. Suppose you have an IIS website, and its application pool account is configured with unconstrained delegation. The site also has Windows Authentication enabled, allowing native Kerberos authentication. It uses a SQL server backend for business data. You, with your Domain Admin account, browse to this website and authenticate to it. The website, using unconstrained delegation can now get a service ticket from a DC to the SQL service, and do so in your name.

![Alt text](https://github.com/enderphan94/OffensiveWindowsSecurity/blob/master/images/delegation_forwarded_tgt.png)

As shown in preceding figure, you can easily see step 10, Service 1 makes a request to Service 2 by a KRB_AP_REQ, acting as the user. Because the TGT ticket was stored in memory and thus it no longer asks user make any authentication again, it just personates as an authenticated user by having a TGT ticket.

**Security risk: **

There are several attacks against delegation that can be perpetrated. Once you turn on unconstrained delegation to a computer, any time an account connects to that computer for any reason, their ticket-granting ticket (TGT) is stored in memory so it can be used later by the computer for impersonation. Let’s say you enable this option on a computer you have administrative access to and then get a Domain Admin user to access the computer over the Common Internet File System (CIFS) by accessing a shared folder. Without unconstrained delegation on, only the ticket-granting server (TGS) would be stored in memory on your compromised machine. This ticket gives access only to the CIFS service on your machine so you can’t use it to move laterally. However, with unconstrained delegation enabled, when the privileged user connects to your machine, their TGT will be stored in memory, which can be replayed to move laterally and compromise a domain controller.

With unconstrained delegation you need to trust the application to do the right thing. But perhaps it won't. Remember that you logged on as Domain Admin? The site can create a ticket to whatever service it likes, as you, a Domain Admin. It could go to a DC, and change the Enterprise Admin group. It could get the hash of the krbtgt account. Or, it might download an interesting file from the HR department.

![Alt text](https://github.com/enderphan94/OffensiveWindowsSecurity/blob/master/images/unconstr.png)

# What is constrained delegation?
The constrained delegation extension allows a service to obtain service tickets (under the delegated user's identity) to a restricted list of other services running on specific servers on the network after it has been presented with a service ticket, which may be a service ticket obtained through protocol transition.

Constrained delegation provides a way for domain administrators to limit the network resources that a service trusted for delegation can access to a restricted list of network resources. This is accomplished by configuring the account under which the service is running to be trusted for delegation to a specific instance of a service running on a specific computer or to a set of specific instances of services running on specific computers
Constrained delegation lets you limit the back-end services for which a front-end service can request tickets on behalf of another user. 

**Example:** The web-browser-to-IIS-to-SQL-Server scenario. In this scenario, a user navigates to a web-based reports server hosted on Microsoft IIS, which retrieves data using an authenticated connection to a Microsoft SQL Server system. Using constrained delegation, you can limit the IIS server (the front end) so that it can authenticate the user only to SQL Server (the back end) and no other service or application.

To enforce constrained delegation, Active Directory maintains a list of the SPNs of the instances of services to which a service running under a specific account is allowed to delegate, that is, to obtain service tickets that can be used for constrained delegation. This list of SPNs is stored in the new Active Directory ms-DS-Allowed-to-Delegate-to attribute of computer and user accounts on computers that are running Windows Server 2008. When a Windows Server 2008 KDC processes a service ticket request by using the constrained delegation extension, the KDC verifies that the SPN of the target service is included in the list of SPNs in the ms-DS-Allowed-to-Delegate-to attribute.

![Alt text](https://github.com/enderphan94/OffensiveWindowsSecurity/blob/master/images/Constrained.png)

# Why is unconstrained delegation an issue in win10?
According to MS documents regarding Windows Defender Credential Guard in Win10. When you enable Windows Defender Credential Guard, you can no longer use Kerberos unconstrained delegation or DES encryption. Unconstrained delegation could allow attackers to extract Kerberos keys from the isolated LSA process. Use constrained or resource-based Kerberos delegation instead.

# Solutions
**Detection**

Detecting delegation activity requires identification of where delegation is occurring. From those in-scope systems where delegation occurs, it possible to identify which accounts where delegating credentials and which users' accounts were actually delegated. This can be important for both proactively assessing the types of accounts that are performing delegation, as well as forensically analyzing accounts that may have been exposed during a compromise. Mapping accounts trusted for delegation can be easily achieved by querying the Active Directory.

We should have proper monitoring solution for privileged users on what actions they are performing, starting with logons. To detect abnormal and potentially malicious activity, like a logon from an inactive or restricted account, users logging on outside of normal working hours, concurrent logons to many resources, etc.

Starting with Windows 8 and Server 2012, event ID 4624 now specifies the impersonation type that was created when a user logs on.

![Alt text](https://github.com/enderphan94/OffensiveWindowsSecurity/blob/master/images/Event.PNG)

Here's an example of Event ID 4624 triggered in the back-end server after the delegation occurred

**Mitigation**

The high-level answer is easy: convert to constrained or resource-based delegation. 

In practice this conversion may not be so easy. The application may simply not work with anything but unconstrained delegation; especially non-Windows machines may have this problem. 

* Accept the risk, and move on. Make sure to involve a security officer for approval, if applicable to your company.
* Recognize that the affected accounts operate (almost) on DC security level, and put the account and servers under control of the Domain Administrators (real people, not the group).
* Enable Kerberos auditing using an advanced audit policy on all DCs, and start monitoring for tickets from delegated accounts to unusual services. Not easy, but software exists to help with this.
* Set outbound (!) firewall restrictions on the servers using the unconstrained delegated account.
* Looking at it from another angle, it is also possible to specifically protect your important admin accounts while leaving the application alone. These accounts would then not be able to use Kerberos delegation of any kind. 

For each account that you want to protect, open its properties in ADU&C, and set the checkbox "Account is sensitive and cannot be delegated". This simply blocks all delegation scenarios.
Add the accounts that you want to protect to the group "Protected Users". This groups blocks its members from using Kerberos delegation, blocks NTLM, forces AES, disables cached logon, and more. 

Readmore:
https://www.blackhat.com/docs/asia-17/materials/asia-17-Hart-Delegate-To-The-Top-Abusing-Kerberos-For-Arbitrary-Impersonations-And-RCE-wp.pdf
https://blog.stealthbits.com/unconstrained-delegation-permissions/
https://msdn.microsoft.com/en-us/library/cc246072.aspx