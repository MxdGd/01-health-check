# F-01: Visitors are on the same network as the file server

**Problem:** the network is flat, so a guest device can reach FILESRV01.

**Evidence:** from visitor01, TCP 5985 (WinRM, remote management) was open and TCP 445 (file sharing) was filtered. See [the scan](../evidence/f01-visitor-scan.txt).

**Risk:** a guest on the Wi-Fi can reach the login for the file server's remote management. With a weak or leaked password, they could read or delete company files.

**Severity:** Medium. A guest can reach the login easily, but still needs a valid password. The damage would be serious if they got one.

**Fix:**

1. Put guests on a separate network (guest Wi-Fi or VLAN), with a firewall rule blocking it from the company network.
2. Allow TCP 5985 on FILESRV01 only from the administrator's PC.

**How to verify:** repeat the scan from the guest network. Ports 5985 and 445 should both be unreachable.

**Not tested:** logging in from the visitor, and access to files (no share exists yet).
