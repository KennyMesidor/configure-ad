# configure-ad

<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>On-premises Active Directory Deployed in the Cloud (Azure)</h1>
This tutorial outlines the implementation of on-premises Active Directory within Azure Virtual Machines.<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- PowerShell

<h2>Operating Systems Used </h2>

- Windows Server 2022
- Windows 10

<h2>Deployment and Configuration Steps</h2>

<p>
<img src="https://i.imgur.com/FiST5JT.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
We will create two virtual machines: a Windows Server 2022 VM named DC-1 and a Windows 10 VM named Client1. Both machines should be connected to the same virtual network (VNet). After deployment, configure the IP address on the domain controller (DC-1) by changing it from dynamic to static. This ensures that the client machine can join the domain and reliably use DC-1 as its DNS server.
</p>
<br />

<p>
<img src="https://i.imgur.com/wIfUJdl.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Next, RDP into the domain controller and disable the firewall for the Domain, Private, and Public profiles. To do this, right-click the Start menu, select Run, and enter wf.msc. In the Windows Defender Firewall console, turn off the firewall for all three profiles.
</p>
<br />

<p>
<img src="https://i.imgur.com/ER2Lw3V.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Next, update the DNS settings on Client1 by setting its DNS server to the static private IP address of DC-1 through the Azure portal’s networking configuration. After updating the DNS entry, restart both virtual machines to ensure the new configuration takes effect.
</p>
<br />

<p>
<img src="https://i.imgur.com/0zFPyiA.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<img src="https://i.imgur.com/xm02kle.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Next, RDP into the Client1 virtual machine and use PowerShell to ping DC-1’s IP address. The ping should succeed now that the firewall on DC-1 has been disabled. Then, run ipconfig /all on Client1 to verify that DC-1 is correctly set as the DNS server for the machine.
</p>
<br />

<p>
<img src="https://i.imgur.com/oBYt50h.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Next, we’ll install Active Directory Domain Services (AD DS) on the domain controller using Server Manager.
</p>
<br />

<p>
<img src="https://i.imgur.com/1UY0lrq.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
We’ll then promote DC-1 to a domain controller and create a new forest using the domain name mydomain.com.
</p>
<br />

<p>
<img src="https://i.imgur.com/lRyBbvA.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Next, open Active Directory Users and Computers and create two organizational units—_EMPLOYEES and _ADMINS. To do this, right-click mydomain.com, select New, and then choose Organizational Unit.
</p>
<br />

<p>
<img src="https://i.imgur.com/lj5a6an.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
In the _ADMINS organizational unit, create a new user named Ken Doe with the username ken_admin.
</p>
<br />

<p>
<img src="https://i.imgur.com/lHZsq7U.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Next, add Ken Doe to the Domain Admins group. Right-click the user, select Properties, go to the Member Of tab, and click Add. In the “Enter object names” field, type Domain Admins and press Enter to finalize the assignment.
</p>
<br />

<p>
<img src="https://i.imgur.com/x1tbaQ1.png height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Now, sign out of DC-1 and reconnect via RDP using the credentials mydomain.com\ken_admin along with the assigned password. This account will be used for all future logins to DC-1.
<br />

<p>
<img src="https://i.imgur.com/sWL89qz.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Next, we’ll join Client1 to the domain. RDP into the VM, right-click the Start menu, and select System. Choose Rename this PC (Advanced), then click Change. Select Domain and enter mydomain.com. After confirming the change, the VM will restart to complete the domain join process.
</p>
<br />

<p>
<img src="https://i.imgur.com/wsOjP9T.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Return to DC-1 and open Active Directory Users and Computers. Under mydomain.com, create a new organizational unit named _CLIENTS.
</p>
<br />

<p>
<img src="https://i.imgur.com/HgTs346.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Next, log into the Client1 VM using the ken_admin account. Right-click the Start menu, select System, and then open the Remote Desktop settings. Choose Select users that can remotely access this PC and add the Domain Users group to grant them RDP access to the VM.
</p>
<br />

<p>
<img src="https://i.imgur.com/DoCgqOP.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
https://github.com/joshmadakor1/AD_PS/blob/master/Generate-Names-Create-Users.ps1 Log in to DC-1 as ken_admin and open PowerShell ISE as an administrator. Create a new file, paste the script into it, and execute it. Observe as the accounts are created automatically.
</p>
<br />

<p>
<img src="https://i.imgur.com/Ca3ShWL.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
After running the script, open Active Directory Users and Computers (ADUC) and confirm that the user accounts were successfully created in the _EMPLOYEES organizational unit.
</p>
<br />

<p>
<img src="https://i.imgur.com/PWd6tW8.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Finally, log in to the Client1 VM using one of the user accounts created by the PowerShell script, entering the username and the default password Password1. After logging in, open PowerShell to confirm that you are signed in as one of the script-generated users.
</p>
<br />
