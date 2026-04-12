# Lab 06: Security ACL and Segmentation

> Build and verify basic network security controls with standard ACLs, extended ACLs, and segmentation validation.

---

## Lab Goals

By the end of this lab, you will be able to:

- Create standard and extended ACLs on a router
- Apply ACLs to the correct interface and direction
- Permit business-required traffic while denying unnecessary traffic
- Validate behavior with ping, traceroute, and ACL hit counters
- Explain how ACLs support Zero Trust-style least privilege

---

## Domain Alignment

- Domain 4.1: Security concepts (least privilege, implicit deny)
- Domain 4.2: Threat mitigation (filtering unauthorized access)
- Domain 4.3: Secure architecture (segmentation and policy enforcement)
- Domain 5.0: Troubleshooting blocked or permitted flows

---

## Topology

```text
PC-A (10.10.10.10/24) ---- SW1 ---- R1 ---- SW2 ---- SRV-B (10.20.20.20/24)
                              |
                              +---- SRV-C (10.30.30.30/24)
```

- VLAN/Network A: Users (10.10.10.0/24)
- VLAN/Network B: App servers (10.20.20.0/24)
- VLAN/Network C: Admin servers (10.30.30.0/24)

Target policy:

- Users can reach HTTP/HTTPS on SRV-B
- Users cannot reach SSH on SRV-B
- Users cannot reach SRV-C at all
- Admin subnet can reach all services everywhere

---

## Prerequisites

- Cisco Packet Tracer (or equivalent simulator)
- Basic router interface configuration complete
- End hosts configured with IP, mask, and default gateway

---

## Step 1: Baseline Connectivity

From PC-A, test before ACLs:

```bash
ping 10.20.20.20
ping 10.30.30.20
```

Document what is currently reachable.

---

## Step 2: Create Standard ACL (Quick Isolation)

Use a standard ACL to block Users subnet from reaching Admin subnet destination interface.

```cisco
R1(config)# access-list 10 deny 10.10.10.0 0.0.0.255
R1(config)# access-list 10 permit any
R1(config)# interface g0/2
R1(config-if)# ip access-group 10 out
```

Why `out` on destination side: standard ACLs match source only, so placing them near destination avoids overblocking other traffic.

---

## Step 3: Create Extended ACL (Service-Level Filtering)

Allow web traffic from Users to App server, deny SSH, then allow other required traffic.

```cisco
R1(config)# ip access-list extended USERS-TO-APPS
R1(config-ext-nacl)# permit tcp 10.10.10.0 0.0.0.255 host 10.20.20.20 eq 80
R1(config-ext-nacl)# permit tcp 10.10.10.0 0.0.0.255 host 10.20.20.20 eq 443
R1(config-ext-nacl)# deny tcp 10.10.10.0 0.0.0.255 host 10.20.20.20 eq 22
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# exit
R1(config)# interface g0/0
R1(config-if)# ip access-group USERS-TO-APPS in
```

Why `in` near source: extended ACLs should be close to the source to stop unwanted traffic early.

---

## Step 4: Verification

Run checks from PC-A and admin host:

```bash
ping 10.20.20.20
tracert 10.20.20.20
```

On router:

```cisco
show access-lists
show ip interface g0/0
show ip interface g0/2
```

Expected outcomes:

- HTTP/HTTPS to SRV-B is allowed
- SSH to SRV-B is denied
- Any traffic from Users to SRV-C is denied
- Admin subnet traffic remains allowed

---

## Step 5: Troubleshooting Drills

Introduce one mistake at a time, then fix it:

1. Apply ACL in wrong direction and diagnose
2. Put deny after permit-any and observe no effect
3. Use wrong wildcard mask and detect overblocking
4. Remove explicit permit and trigger implicit deny unexpectedly

---

## Knowledge Check

1. Why are standard ACLs generally placed near destination?
2. What is the practical impact of ACL order?
3. What does implicit deny mean in real traffic terms?
4. Why is `permit ip any any` sometimes necessary in labs but dangerous in production?
5. Which verification command proves actual match counts?

---

## Extension Challenge (ZTA Scenario)

Convert the policy to stricter least privilege:

- Remove `permit ip any any`
- Permit only DNS, NTP, HTTP/HTTPS required for business function
- Document each allowed flow with a business justification

This models a Zero Trust approach: "deny by default, allow only explicitly approved paths."

---

Previous: [Lab 05 — Wireless AP Configuration](Lab_05_Wireless_AP_Configuration.md) | Back: [Labs README](README.md)
