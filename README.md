# Identity-Lifecycle-Management
This phase demonstrates how an organization securely manages employee identities throughout the employment lifecycle using Windows Server 2019 Active Directory Domain Services (AD DS).

I am simulating three real-world HR and IT scenarios: Joiner, Mover and Leaver (JML).
The objective is not just to create and delete accounts. It is to demonstrate how IAM protects business resources, enforces least-privilege access, prevents unauthorized access and ensures employees have the correct permissions as their responsibilities change.

# Program Walk-Through:

<p align="center">
Four Shared Folders on The Network: <br/>
<img src="https://i.imgur.com/E8SykYS.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Sharing Admin Security Group (GG_Admin) Folder Over a Network:  <br/>
<img src="https://i.imgur.com/dmf1wTP.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Configuring NTFS Permissions on Admin Folder: <br/>
<img src="https://i.imgur.com/2AGx6nK.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Test Access Granted Using Windows 10 Domain Client:  <br/>
<img src="https://i.imgur.com/UMW9SJi.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Confirmation Test That Unauthorized Departments Cannot Access Other Departmental Folder:  <br/>
<img src="https://i.imgur.com/Afe3QvF.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
