
# Milestone 1

| Task                              | Systems Involved              | How to Test                                                                 |
|-----------------------------------|-------------------------------|------------------------------------------------------------------------------|
| Routing (System ↔ System)         | WKS1, WKS2                    | `ping <other workstation IP>` → should receive replies                      |
| Routing (System → Internet)       | WKS1, WKS2                    | `ping 8.8.8.8` or open a website → confirms internet connectivity           |
| Domain Join                       | WKS1, WKS2, Domain Controller | Check System Properties → domain listed; login with domain account          |
| Authentication via AD             | WKS1, WKS2, Domain Controller | `whoami` → shows domain\user; successful domain login                       |
| ADDS Redundancy                   | DC1, DC2                      | Shut down one DC and try to access domain through mgmt                      |
| AD Failover                       | DC1, DC2, WKS1/WKS2           | Shut down one DC → users can still log in from other DC                     |
| DNS via AD                        | WKS1, WKS2, DC1, DC2          | `nslookup <domain>` → resolves using AD DNS servers                         |


# Milestone 2

| Task | Systems Involved | How to Test |
|------|-----------------|-------------|
| Ansible Controller & Nodes | mgmt02, all nodes | Run `ansible all -m ping` from mgmt02 → all nodes return `pong` |
| Util Domain Join | UTIL, Domain Controller | Check System Properties on UTIL → domain listed; login with domain account |
| Redundant DHCP | DHCP Server 1, DHCP Server 2 | Shut down one DHCP server → new client still receives an IP lease from the other |

## Final Milestone
 
| # | Requirement | Systems Involved | How to Test |
|---|---|---|---|
| 1 | Redundant AD Infrastructure | DC1, DC2, W1, W2, MGMT1 | Shut down DC1 → log in to W1 with a domain account and open ADUC. Repeat with DC2 shut down instead. Both should work independently |
| 2 | Redundant DHCP | DHCP1, DHCP2 | Shut down DHCP1 → on W1 run `ipconfig /release` then `ipconfig /renew` → should receive a new IP lease from DHCP2. Repeat with DHCP2 shut down |
| 3 | Ansible Interactive | MGMT2, DC1, DC2, DFS1, DFS2, UTIL, Linux systems | From MGMT2 run `ansible all -m ping` → all non-Windows, non-firewall systems return pong. Run an ad-hoc command e.g. `ansible all -m command -a "uptime"` against all targets |
| 4 | Ansible Deploy App to Util | MGMT2, UTIL | From MGMT2 run the Ansible playbook targeting UTIL → application installs without errors. SSH to UTIL and confirm the application is installed and running. Can check on W01 on http//172/16/1/15:9090|
| 5 | AD Infrastructure & Domain Join | DC1, DC2, DFS1, DFS2, MGMT1, W1, W2, Linux system | On each Windows machine check System Properties → domain shows as `groupname.local`. On the Linux system run `realm list` or `id <domainuser>` → confirms domain join |
| 6 | Group Sudo — linux-admins | DC1, Linux system | In ADUC confirm the `linux-admins` security group exists and has members. SSH to the Linux system as a member of `linux-admins` and run `sudo -i` → should get a root shell without errors |
| 7 | Docker Wiki | UTIL or designated Docker host | Run `docker ps` → wiki container shows as running. Open the wiki URL in a browser → page loads. Confirm it is not WordPress |
| 8 | GPO Wallpaper | DC1, W1, W2, MGMT1 | Log in to W1, W2, and MGMT1 → corporate wallpaper should be set as the desktop background. Run `gpresult /r` on each machine → confirm **Corporate Wallpaper** appears under Applied Group Policy Objects in USER SETTINGS |
| 9 | GPO Remote Desktop between W1 and W2 | DC1, W1, W2 | From W1 open Remote Desktop Connection → connect to W2's IP → session opens successfully. Repeat from W2 to W1 |
| 10 | Profiles and Shares on DFS | DC1, DFS1, DFS2, W1, W2 | Log in to W1 as a domain user → open File Explorer and confirm the home directory maps to the DFS share e.g. `\\groupname.local\users\<username>`. Log in as the same user on W2 → profile and files follow |
| 11 | Ansible — apt package install | MGMT2, Ubuntu/Debian node | Run the Ansible playbook `ansible-playbook /etc/ansible/playbooks/apt_install.yml -K` and enter password→ no errors. SSH to the target and run `dpkg -l <packagename>` → package shows as installed |
| 12 | Ansible — yum package install | MGMT2, CentOS/Rocky node | Run the Ansible playbook `ansible-playbook /etc/ansible/playbooks/yum_install.yml -K` → no errors. SSH to the target and run `rpm -q <packagename>` → package shows as installed |
| 13 | Ansible — Linux local user | MGMT2, target Linux node | Run the Ansible playbook `ansible-playbook /etc/ansible/playbooks/add_linux_user.yml-K` → no errors. SSH to the target and run `id <newusername>` → user exists. Confirm SSH or password login works |
| 14 | Ansible — Windows domain user | MGMT2, DC1 | Run the Ansible playbook `ansible-playbook /etc/ansible/playbooks/add_windows_user.yml` → no errors. Open ADUC on DC1 and confirm the new user account exists. Log in to W1 or W2 with the new domain account → login succeeds |