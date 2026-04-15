Primary DHCP Server (172.16.1.10)
bashsudo nano /etc/dhcp/dhcpd.conf
confauthoritative;

option domain-name "GroupB1.local";
option domain-name-servers 172.16.1.12, 172.16.1.13;
default-lease-time 600;
max-lease-time 7200;

failover peer "dhcp-failover" {
  primary;
  address 172.16.1.10;
  port 647;
  peer address 172.16.1.11;
  peer port 647;
  max-response-delay 30;
  max-unacked-updates 10;
  mclt 1800;
  split 128;
  load balance max seconds 3;
}

subnet 172.16.1.0 netmask 255.255.255.0 {
  option routers 172.16.1.2;
  option subnet-mask 255.255.255.0;
  option domain-name-servers 172.16.1.12, 172.16.1.13;
  option domain-name "GroupB1.local";

  pool {
    failover peer "dhcp-failover";
    range 172.16.1.100 172.16.1.150;
  }
}

Secondary DHCP Server (172.16.1.11)
bashsudo nano /etc/dhcp/dhcpd.conf
confauthoritative;

option domain-name "GroupB1.local";
option domain-name-servers 172.16.1.12, 172.16.1.13;
default-lease-time 600;
max-lease-time 7200;

failover peer "dhcp-failover" {
  secondary;
  address 172.16.1.11;
  port 647;
  peer address 172.16.1.10;
  peer port 647;
  max-response-delay 30;
  max-unacked-updates 10;
  load balance max seconds 3;
}

subnet 172.16.1.0 netmask 255.255.255.0 {
  option routers 172.16.1.2;
  option subnet-mask 255.255.255.0;
  option domain-name-servers 172.16.1.12, 172.16.1.13;
  option domain-name "GroupB1.local";

  pool {
    failover peer "dhcp-failover";
    range 172.16.1.100 172.16.1.150;
  }
}

On Both Servers
bash# Set the listening interface (check yours with: ip a)
sudo nano /etc/default/isc-dhcp-server
# Set: INTERFACESv4="ens18"

# Enable and start
sudo systemctl enable isc-dhcp-server
sudo systemctl start isc-dhcp-server

# Open firewall ports
sudo ufw allow 67/udp
sudo ufw allow 647/tcp

# Check status
sudo systemctl status isc-dhcp-server