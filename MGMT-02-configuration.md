## MGMT02 Setup 

### Initial Domain Setup

* Create a new sudo user from the default champuser 

* Make a new config file for the Network using Netplan

<img width="546" height="217" alt="image" src="https://github.com/Skirmigle/Picture-Directory/blob/main/Mgmt02-1%20Screenshot.png" />

### Connecting to the Domain

* Edit /etc/systemd/resolved.conf

<img width="1032" height="570" alt="image" src="https://github.com/user-attachments/assets/0860585a-e8d5-498c-8d18-f982b8954829" />

* Inside the file, Change and tag out the DNS and domain variables

* Run `sudo apt update`

* Run `sudo apt install realmd sssd sssd-tools adcli libnss-sss libpam-sss`

* When that downloads, this should mean you're ready to join the domain. After that, you should discover the Domain.

* `sudo realm discover GroupB1.local` 

* After this command works successfully, run `sudo realm join -U Admin GroupB1.local`

After this, confirm with `realm list`

<img width="308" height="234" alt="image" src="https://github.com/user-attachments/assets/9a2404bd-0126-4569-92d5-8bf783df5798" />