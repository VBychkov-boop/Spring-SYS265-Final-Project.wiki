## MGMT01:

- Start by making a new domain group in the server manager called "Linux-Admins".

- Then make a new Linux admin user and add it to the group.

## Util:

- Configure Sudo for the Linux admins group using the following commands on the Linux device: `sudo visudo -f /etc/sudoers.d/linux-admins`

- edit the file you enter to look like this:

<img width="1032" height="258" alt="image" src="https://github.com/Skirmigle/Picture-Directory/blob/main/Screenshot%202026-04-24%20013255.png" />

- Then set the proper permissions for the file: `sudo chmod 440 /etc/sudoers.d/linux-admins`

- Next, edit /etc/sssd/sssd.conf and make sure the following are set:

<img width="516" height="516" alt="image" src="https://github.com/Skirmigle/Picture-Directory/blob/main/Screenshot%202026-04-24%20013632.png" />


- Restart SSSD after changes: `sudo systemctl restart sssd`

## Test:

- To test whether the group is working correctly enter the following commands and see if you get the same output:

<img width="1032" height="208" alt="image" src="https://github.com/Skirmigle/Picture-Directory/blob/main/Screenshot%202026-04-24%20014000.png" />