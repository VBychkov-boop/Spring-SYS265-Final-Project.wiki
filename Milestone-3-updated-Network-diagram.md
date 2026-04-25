
```@startuml
nwdiag {
  network WAN {
    address = "10.0.17.x/24"
    ISP_Gateway [address = "10.0.17.1"]
    pfSense_Firewall [address = "10.0.17.50"]
  }

  network LAN {
    address = "172.16.1.x/24"
    pfSense_Firewall [address = "172.16.1.2"]
    DC01_Server2019Core_ADDS_DNS [address = "172.16.1.12"]
    DC02_Server2019Core_ADDS_DNS [address = "172.16.1.13"]
    MGMT_Server2019GUI [address = "172.16.1.14"]
    MGMT02_Ubuntu [address = "172.16.1.99"]
    W01_Windows10 [address = "DHCP Assigned"]
    W02_Windows10 [address = "DHCP Assigned"]
    Util_Ubuntu [address = "172.16.1.15"]
    DHCP01_Ubuntu [address = "172.16.1.10"]
    DHCP02_Ubuntu [address = "172.16.1.11"]
    DFS01 [Assigned]
    DFS02 [Assigned]
  }
}
@enduml
@enduml
```


<img width="1856" height="269" alt="image" src="https://github.com/user-attachments/assets/6d721774-ffc9-4cb5-a973-13fbd9b570d2" />

