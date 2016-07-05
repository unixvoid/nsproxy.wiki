**nsproxy** is a DNS proxy and cluster manager written in go. This project acts as a normal DNS server (in addition to the cluster managment) and allows the use of custom DNS entries. Currently nsproxy fully supports A, AAAA, and CNAME entries with more in the works.

## Use Cases
Because nsproxy acts as a standalone DNS server its use cases can be pretty broad.  If the config is set for using 'clustermanager' nsproxy can act as a full blown load balancer and route traffic across live hosts.  The following are just a few use cases where nsproxy can be used.

* **standard DNS**
* **distributed DNS**
* **simple load balancer**
* **advanced load balancer** 