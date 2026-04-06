# Requirements Verification Matrix (RVM)

| Task                              | Systems Involved              | How to Test                                                                 |
|-----------------------------------|-------------------------------|------------------------------------------------------------------------------|
| Routing (System ↔ System)         | WKS1, WKS2                    | `ping <other workstation IP>` → should receive replies                      |
| Routing (System → Internet)       | WKS1, WKS2                    | `ping 8.8.8.8` or open a website → confirms internet connectivity           |
| Domain Join                       | WKS1, WKS2, Domain Controller | Check System Properties → domain listed; login with domain account          |
| Authentication via AD             | WKS1, WKS2, Domain Controller | `whoami` → shows domain\user; successful domain login                       |
| ADDS Redundancy                   | DC1, DC2                      | Run `repadmin /replsummary` → no failures                                   |
| AD Failover                       | DC1, DC2, WKS1/WKS2           | Shut down one DC → users can still log in from other DC                     |
| DNS via AD                        | WKS1, WKS2, DC1, DC2          | `nslookup <domain>` → resolves using AD DNS servers                         |
