# Identity-Lifecycle-Management
This phase demonstrates how an organization securely manages employee identities throughout the employment lifecycle using Windows Server 2019 Active Directory Domain Services (AD DS).

I am simulating two real-world HR and Finance scenarios: Joiner, Mover and Leaver (JML).
The objective is not just to create and delete accounts. It is to demonstrate how IAM protects business resources, enforces least-privilege access, prevents unauthorized access and ensures employees have the correct permissions as their responsibilities change.

# Program Walk-Through:

<p align="center">
Joiner-New HR Employee: <br/>
<img src="https://i.imgur.com/kKMcTDQ.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
User Properties of The New HR Employee:  <br/>
<img src="https://i.imgur.com/z32xAAP.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Joiner GG_HR Security Group Membership: <br/>
<img src="https://i.imgur.com/Yx28LAg.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
 Mover: Moving Peter Sesay from HR to Finance Department: <br/>
<img src="https://i.imgur.com/vHEhkMB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
  Mover: To confirm the removal of Peter Sesay from the HR security group to the Finance security group: <br/>
<img src="https://i.imgur.com/QHltCOj.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
   Mover: Getting an error in an attempt to move Peter Sesay from the HR security group to the Finance security group: <br/>
<img src="https://i.imgur.com/N0UemBh.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
    Mover: The error was the result of protecting the user from accidental deletion. I therefore unchecked the box to allow the move of the user: <br/>
<img src="https://i.imgur.com/s7HX7vz.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
     Mover: Confirmation that the user, Peter Sesay, is no longer a member of the HR group: <br/>
<img src="https://i.imgur.com/lTuerWO.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
      Mover: User, Peter Sesay, is now successfully moved to the Finance Department and security group: <br/>
<img src="https://i.imgur.com/NJLWbVv.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
       Mover: Updating the properties of the newly moved employee, Peter Sesay, to the Finance Department and security group: <br/>
<img src="https://i.imgur.com/oRf1aaa.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
       Leaver: Account disabled for employee, Peter Sesay, in the Finance Department: <br/>
<img src="https://i.imgur.com/HNcu1qK.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
       Leaver: Removing group membership from the Finance Department security group: <br/>
<img src="https://i.imgur.com/q2kQle1.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
       Leaver: Account moved to Disabled Accounts: <br/>
<img src="https://i.imgur.com/TsZsn67.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
       Leaver: Access permission verified that Peter Sesay is no longer a member of the Finance security group: <br/>
<img src="https://i.imgur.com/3JOjF21.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
       Leaver: Reviewing permission and group assignment for the disabled account for Peter Sesay: <br/>
<img src="https://i.imgur.com/3wJC16L.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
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
