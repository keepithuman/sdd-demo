# Use Case: Cisco Device Onboarding (Day-0 / Day-1)

## 1. Problem Statement

Adding a new Cisco device to the network requires manually updating multiple systems — NetBox for IP/inventory records, SolarWinds for monitoring, and ServiceNow CMDB for the configuration item record. Each step is a separate tool and a separate login. Devices sit untracked and unmonitored until someone gets around to it.

**Goal:** Automate batch onboarding of Cisco devices — from initial reachability check through system registration and verification — so that a batch of devices goes from powered-on to fully registered and monitored with a single workflow trigger. No base config push is in scope.

---

## 2. High-Level Flow

```
Discovery  →  Register  →  Verify  →  Close Out
    |              |           |            |
 Confirm        Add to      Ping,        Update
 device is      NetBox      SSH,         ServiceNow
 reachable,     (IP +       verify       change ticket,
 collect        device      NetBox and   generate
 hostname,      record) +   ServiceNow   evidence
 model,         ServiceNow  CMDB         report
 OS version     CMDB (CI)   records
    |
  FAIL? → Flag device, continue batch
```

---

## 3. Phases

### Discovery
For each device in the batch: confirm reachability over the management network. SSH into the device and collect baseline facts — hostname, management IP, model, serial number, OS version (Cisco IOS-XE or NX-OS). If a device is unreachable, **flag it and continue the batch — do not stop**.

### Register
Create or update the device record in **NetBox**: IP address, hostname, device type (model), site, and OS version. Create or update the **Configuration Item (CI)** in **ServiceNow CMDB** with the same facts. If either registration fails, retry once, then flag the device for manual review.

### Verify
Confirm the device record exists in NetBox with correct data. Confirm the CI exists in ServiceNow CMDB. Ping the management IP. If any check fails, mark the device as partially onboarded and include the failure detail in the report.

### Close Out
Generate a per-device onboarding report (success or failure). Update the **ServiceNow change ticket** with the batch outcome — devices onboarded, devices failed, verification results. Mark successfully onboarded devices as production-ready in NetBox.

---

## 4. Key Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| No base config push | Out of scope | Focus is on registration and visibility, not config management |
| Batch processing with per-device failure isolation | Continue on individual failure | One unreachable device should not block the rest of the batch |
| NetBox as IPAM and network inventory | NetBox handles both | Single source of truth for IP and device records |
| ServiceNow for CMDB and ticketing | Same system for CI and change ticket | Reduces integration points |
| SolarWinds deferred | No adapter available on current platform | Will be added as a follow-on phase |
| Evidence report for every device | Success or failure | Audit trail and ticket update content |

---

## 5. Scope

**In scope:**
- Batch onboarding of Cisco devices (IOS-XE, NX-OS)
- Device discovery: reachability check + fact collection (hostname, IP, model, serial, OS)
- NetBox registration: device record + IP address
- ServiceNow CMDB: CI creation/update
- Post-registration verification (NetBox, ServiceNow, ping)
- ServiceNow change ticket update on completion
- Per-device evidence report

**Out of scope:**
- SolarWinds monitoring enrollment — no adapter on current platform, deferred to future phase
- Base configuration push (NTP, AAA, SNMP, syslog, DNS, banners) — future phase
- Physical racking and cabling
- ZTP/DHCP bootstrap
- Non-Cisco devices
- AAA/TACACS+ validation
- License activation
- Certificate enrollment

---

## 6. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Device unreachable after racking | Discovery fails | Flag and continue batch, report at close out |
| Duplicate IP in NetBox | Registration fails | Check for existing record before creating, update if exists |
| Duplicate CI in ServiceNow | Duplicate records | Query by serial number or hostname before creating |
| Batch partially fails | Mixed results | Per-device status tracked throughout, final report covers all |

---

## 7. Requirements

### What the automation must be able to do

| Capability | Required | If Not Available |
|-----------|----------|------------------|
| Connect to Cisco devices via SSH | Yes | Cannot proceed for that device |
| Collect device facts (hostname, model, serial, OS) | Yes | Cannot register without facts |
| Create/update device records in NetBox via API | Yes | Engineer registers manually |
| Create/update CI records in ServiceNow CMDB via API | Yes | Engineer registers manually |
| Add device to SolarWinds via API | No — deferred | Engineer adds manually (future phase) |
| Update ServiceNow change ticket via API | No | Engineer updates manually |
| Generate per-device onboarding report | Yes | No audit trail |

### What external systems are involved

| System | Purpose | Required | If Not Available |
|--------|---------|----------|------------------|
| NetBox | IP address + device inventory | Yes | Engineer updates manually |
| ServiceNow CMDB | Configuration item record | Yes | Engineer updates manually |
| SolarWinds | Device monitoring and alerting | No — deferred | Engineer adds manually (future phase) |
| ServiceNow (ticketing) | Update change ticket on completion | No | Engineer updates manually |

---

## 8. Batch Strategy

| Strategy | Behavior | When to Use |
|----------|----------|-------------|
| Rolling (default) | Process N devices at a time, continue on individual failure | Standard batch runs |
| Sequential | One device at a time | Troubleshooting or first-time validation |

Default batch concurrency: **5 devices at a time**.

---

## 9. Acceptance Criteria

1. For each device in the batch: hostname, management IP, model, serial number, and OS version are collected via SSH
2. Each device has a record in NetBox with correct IP, hostname, model, and OS version
3. Each device has a CI in ServiceNow CMDB with matching facts
4. Post-registration verification confirms records exist in NetBox and ServiceNow CMDB
6. Unreachable devices are flagged and skipped — the batch continues
7. A per-device evidence report is generated (success or failure)
8. The ServiceNow change ticket is updated with the batch outcome on completion
