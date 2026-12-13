# Test Results: DMZ Lab

These are the tests I ran in Cisco Packet Tracer after finishing the firewall configuration.

| # | Test | Expected | Result | Evidence |
|---|---|---|---|---|
| 1 | Internet-PC opens `http://203.0.113.3` in the browser | Web page loads through the NAT and the OUTSIDE-IN ACL | Pass | `screenshots/internet-pc-web-test.png` |
| 2 | Internet-PC pings `10.1.10.20` (inside PC) | Blocked: the Internet has no route to the private network | Pass: "Destination host unreachable" from the ISP router | `screenshots/internet-pc-ping-tests.png` |
| 3 | Internet-PC pings `203.0.113.3` (Web Server public address) | Blocked: only TCP web ports are allowed to the server | Pass: request timed out | `screenshots/internet-pc-ping-tests.png` |
| 4 | Toledo-PC1 opens `http://172.16.10.10` in the browser | Inside users can reach the DMZ Web Server | Pass | `screenshots/toledo-pc1-web-test.png` |

## What I learned from test 4

The first time I ran test 4 it timed out. I added the INSIDE-IN access list, which did not fix it. The fix turned out to be on the DMZ side. The Packet Tracer ASA appears not to track return traffic from the DMZ to the inside, so the Web Server's replies were dropped. Adding the DMZ-IN access list, which lets each server send only traffic that comes from its own service ports, fixed it. It is also a stronger design, because a hacked DMZ server can answer requests but cannot start new connections into the company network (`screenshots/firewall-dmz-in-acl.png`).
