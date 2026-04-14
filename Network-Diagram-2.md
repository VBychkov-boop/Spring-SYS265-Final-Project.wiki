```plantuml
@startuml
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
    W01_Windows10 [address = "172.16.1.100"]
    W02_Windows10 [address = "172.16.1.145"]
  }
}
@enduml
```