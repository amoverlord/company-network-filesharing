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
<p> A total of 3 more individual accounts were created.</p>
<br />




