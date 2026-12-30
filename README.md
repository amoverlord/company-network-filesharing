<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>Scenario: Company Directory with Network and File Sharing</h1>
<p>This project simulates an imaginary company starting its first network. I'll be using the resources built from here to complete the scenario. I built a domain controller and a domain-joined Windows 11 client, then practiced OUs, users and groups, Group Policy, account lockouts, file share permissions, and troubleshooting with PowerShell and event logs. </p>

- Built the structure that everything else depends on.
- Managed many "computers" from one place
- Practiced common help desk tickets and the security events behind them
- Organized security groups into a real access-control scenario and built a repeatable troubleshooting method.
<br />


<h2>Enviroments and Technologies</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- PowerShell
  
<h2>Operating Systems Used</h2>

- Windows Server 2022
- Windows 11 Pro

<h2>What I Did</h2>

- Organizing the Directory and Provisioning Users
- Group Policy and Remote Desktop Administration
- Account Lockouts, Password Resets, and Security Logs
- File Shares, Permissions, and Troubleshooting

<h2>Deployment and Configuration Steps</h2>

<p>
  <img width="932" height="662" alt="aducStructure" src="https://github.com/user-attachments/assets/dae46f57-5c3a-4b1d-83e6-1109f08dc5d0" />
</p>
<p>
  Started by building an Organizational Unit structure on DC-1.
</p>

<p>
  <img width="506" height="667" alt="usersMemberTAb" src="https://github.com/user-attachments/assets/2b42829a-1929-453b-aef4-ad91af074151" />
</p>
<p>Created a user named "Alex Morgan" to use as a test example for troubleshooting scenarios. Believe one test example wouldn't be enough, so I ran a PowerShell bulk provisioning. </p>
<p>
  <img width="1142" height="522" alt="powerBulkProvision" src="https://github.com/user-attachments/assets/18b35064-70c4-45ed-a57f-20f1bf1d5d93" />
</p>
<p> A total of 3 more individual accounts were created. Each "employee" was organized into the OU group for _EMPLOYEES.</p>
<br />

<p>
  <img width="1006" height="687" alt="gpoLinked" src="https://github.com/user-attachments/assets/2d5426b6-8732-43e1-a2b6-79e6870a6e60" />
</p>
<p>GPO-Client-Workstations was created and is links to _CLIENTS OU</p>

<p>
  <img width="797" height="615" alt="confirmedUsers" src="https://github.com/user-attachments/assets/7ee69613-97a3-4ead-80dd-d7dc3efcc31d" />
</p>
<p>These are the confirmed users who have no admin authorization, and they can RDP to Client-1 via GG-RemoteDesktopUsers membership.</p>

<p>
  <img width="947" height="677" alt="gpotest1" src="https://github.com/user-attachments/assets/cd1082ea-83ac-407c-941b-d9e55c26b181" />
  <img width="1491" height="975" alt="whoamiSuccessReport " src="https://github.com/user-attachments/assets/f0207b15-e668-4432-8dbd-dae3090820fa" />
</p>
<p>To confirm a standard user can RDP to Client-1, I configured a GPO lab test message that displayed when a user signed on to Client-1. After successfully logging in as Taylor Reed, I ran the command prompt "whoami /groups" to confirm the session was running as a standard user in RDP. </p>
<br />

<p>
  Next is the troubleshooting segment of basic help desk work. Starting with someone being locked out.
</p>
<br />

<p>
  <img width="922" height="315" alt="ogLockOutPolicy" src="https://github.com/user-attachments/assets/4acf8fa6-72d6-48b0-812e-3170d3cc369c" />
</p>
<p>I learned what the lockout threshold was using the command "Get-ADDefaultDomainPasswordPolicy".</p>
<p><img width="687" height="180" alt="taylorLockOut" src="https://github.com/user-attachments/assets/52b21804-2e11-4f1e-a83f-79392752a949" />
</p>
<p>Knowing this allows me to purposely lock out a local user on the network. As a walkthrough, I'd verify the user's identity using the proper company process of verification.</p>
<p><img width="1143" height="550" alt="Screenshot 2026-10-05 102411" src="https://github.com/user-attachments/assets/fd2e1837-500c-48eb-b2c0-078445ecc0c3" />
</p>

<p>The lockout shows up in AD and Event Viewer. I would then need to review authentication events and find the likely source of the bad logins. Turns out it was a common case of forgetting their password. A minimum fix that requires me to unlock the account and allow for a password reset.</p>

<p><img width="950" height="442" alt="newLockoutPolicy" src="https://github.com/user-attachments/assets/aef4f9ce-ee79-4dfc-9318-a2ecdf0f090a" />
</p>
<p> I also decided to update the lockout policy to be more reasonable with an extended 5 try threshold</p>

<p><img width="970" height="142" alt="resolvedLockout" src="https://github.com/user-attachments/assets/b297e1e8-6b3e-43f1-bfd8-5e393b36ce1a" />
</p>
<p>Before finishing, I received confirmation that the account works after remediation. The next action would be to notify the user about the situation and prompt them to input a new password.</p>
<br />
<br />

<p> The last scenario is to create restricted folders for specific departments. I'll set the Share permissions and NTFS permissions, which will place locks on the shared folder. </p>
<br />

<p><img width="1002" height="676" alt="securityGoups" src="https://github.com/user-attachments/assets/6acd9331-42ee-41a9-9c35-4f25f33ac615" />
</p>
<p>I created an HR shared folder on DC-1 and set NTFS permissions for the following security groups: 
 </p>
 
- GG-Files-HR-RW
- GG-Files-HR-RO

<p>I then added an employee to each group.</p>

<p><img width="1025" height="642" alt="hrPermissions" src="https://github.com/user-attachments/assets/5c23c4c3-028b-41f8-804e-555df9cac55d" />
</p>
<p>The HR folder NTFS permission was configured as follows:</p>



