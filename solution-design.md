# Solution Design: Cisco Device Onboarding

**Date:** 2026-04-03
**Platform:** https://platform-6-aidev.se.itential.io
**Spec:** customer-spec.md (approved)
**Feasibility:** feasibility.md (approved)
**Build approach:** All new — no reuse

---

## Swimlane Diagram

```
  Engineer          Orchestrator          Discovery          NetBox Child       ServiceNow Child      Verify Child         IAG / Cisco        NetBox API        ServiceNow API
     │                   │                    │                   │                    │                   │                   │                  │                   │
     │  Start workflow   │                    │                   │                    │                   │                   │                  │                   │
     │  (device list +   │                    │                   │                    │                   │                   │                  │                   │
     │   ticket number)  │                    │                   │                    │                   │                   │                  │                   │
     │──────────────────>│                    │                   │                    │                   │                   │                  │                   │
     │                   │                    │                   │                    │                   │                   │                  │                   │
     │                   │  Loop: per device  │                   │                    │                   │                   │                  │                   │
     │                   │  (parallel, max 5) │                   │                    │                   │                   │                  │                   │
     │                   │───────────────────>│                   │                    │                   │                   │                  │                   │
     │                   │                    │  runService       │                    │                   │                   │                  │                   │
     │                   │                    │  (show version,   │                    │                   │                   │                  │                   │
     │                   │                    │   show inventory) │                    │                   │                   │                  │                   │
     │                   │                    │──────────────────────────────────────────────────────────>│                   │                  │                   │
     │                   │                    │                   │                    │                   │                   │                  │                   │
     │                   │                    │  device facts     │                    │                   │                   │                  │                   │
     │                   │                    │  (hostname, model,│                    │                   │                   │                  │                   │
     │                   │                    │   serial, OS, IP) │                    │                   │                   │                  │                   │
     │                   │                    │<──────────────────────────────────────────────────────────│                   │                  │                   │
     │                   │                    │                   │                    │                   │                   │                  │                   │
     │                   │  [unreachable?]    │                   │                    │                   │                   │                  │                   │
     │                   │  flag + continue   │                   │                    │                   │                   │                  │                   │
     │                   │<─ ─ ─ ─ ─ ─ ─ ─ ─│                   │                    │                   │                   │                  │                   │
     │                   │                   │                    │                    │                   │                   │                  │                   │
     │                   │  device facts     │                    │                    │                   │                   │                  │                   │
     │                   │───────────────────────────────────────>│                    │                   │                   │                  │                   │
     │                   │                    │                   │  POST /api/dcim/   │                   │                   │                  │                   │
     │                   │                    │                   │  devices/          │                   │                   │                  │                   │
     │                   │                    │                   │─────────────────────────────────────────────────────────────────────────────>│                   │
     │                   │                    │                   │  POST /api/ipam/   │                   │                   │                  │                   │
     │                   │                    │                   │  ip-addresses/     │                   │                   │                  │                   │
     │                   │                    │                   │─────────────────────────────────────────────────────────────────────────────>│                   │
     │                   │                    │                   │  record created    │                   │                   │                  │                   │
     │                   │                    │                   │<─────────────────────────────────────────────────────────────────────────────│                   │
     │                   │  NetBox done       │                   │                    │                   │                   │                  │                   │
     │                   │<───────────────────────────────────────│                   │                    │                   │                  │                   │
     │                   │                    │                   │                    │                   │                   │                  │                   │
     │                   │  device facts      │                   │                    │                   │                   │                  │                   │
     │                   │────────────────────────────────────────────────────────────>│                   │                   │                  │                   │
     │                   │                    │                   │                    │  POST /api/now/    │                   │                  │                   │
     │                   │                    │                   │                    │  table/cmdb_ci_*   │                   │                  │                   │
     │                   │                    │                   │                    │───────────────────────────────────────────────────────────────────────────────>│
     │                   │                    │                   │                    │  CI created        │                   │                  │                   │
     │                   │                    │                   │                    │<───────────────────────────────────────────────────────────────────────────────│
     │                   │  ServiceNow done   │                   │                    │                   │                   │                  │                   │
     │                   │<────────────────────────────────────────────────────────────│                   │                   │                  │                   │
     │                   │                    │                   │                    │                   │                   │                  │                   │
     │                   │  run verify        │                   │                    │                   │                   │                  │                   │
     │                   │────────────────────────────────────────────────────────────────────────────────>│                   │                  │                   │
     │                   │                    │                   │                    │                   │  GET /api/dcim/    │                  │                   │
     │                   │                    │                   │                    │                   │  devices/?name=*   │                  │                   │
     │                   │                    │                   │                    │                   │──────────────────────────────────────>│                   │
     │                   │                    │                   │                    │                   │  GET /api/now/     │                  │                   │
     │                   │                    │                   │                    │                   │  table/cmdb_ci_*   │                  │                   │
     │                   │                    │                   │                    │                   │─────────────────────────────────────────────────────────>│
     │                   │                    │                   │                    │                   │  ping mgmt IP      │                  │                   │
     │                   │                    │                   │                    │                   │  verify results    │                  │                   │
     │                   │  verify result     │                   │                    │                   │                   │                  │                   │
     │                   │<────────────────────────────────────────────────────────────────────────────────│                   │                  │                   │
     │                   │                    │                   │                    │                   │                   │                  │                   │
     │                   │  [all devices done]│                   │                    │                   │                   │                  │                   │
     │                   │  build batch report│                   │                    │                   │                   │                  │                   │
     │                   │  PATCH change ticket                   │                    │                   │                   │                  │                   │
     │                   │────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────>
     │                   │  ticket updated    │                   │                    │                   │                   │                  │                   │
     │                   │<────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
     │                   │                    │                   │                    │                   │                   │                  │                   │
     │  batch report     │                    │                   │                    │                   │                   │                  │                   │
     │  (per-device      │                    │                   │                    │                   │                   │                  │                   │
     │   status)         │                    │                   │                    │                   │                   │                  │                   │
     │<──────────────────│                    │                   │                    │                   │                   │                  │                   │
```

---

## Data Flow

```
INPUT (Orchestrator)
─────────────────────────────────────────────────────────────
{
  "devices": [
    { "mgmt_ip": "10.0.0.1", "site": "NYC-DC1" },
    { "mgmt_ip": "10.0.0.2", "site": "NYC-DC1" }
  ],
  "change_ticket": "CHG0012345"
}

                        │
                        ▼

DISCOVERY (per device)  ← runService → selab-compute-iag → Cisco SSH
─────────────────────────────────────────────────────────────
Input:  { mgmt_ip, site }

Output: {
  "hostname": "NYC-RTR-01",
  "mgmt_ip": "10.0.0.1",
  "model": "Cisco ISR4451",
  "serial": "FDO2149A0XY",
  "os_version": "IOS-XE 17.9.3",
  "platform": "iosxe",
  "site": "NYC-DC1",
  "reachable": true
}

  [unreachable] → { "reachable": false, "error": "SSH timeout" }

                        │
                        ▼

REGISTER — NETBOX       ← genericAdapterRequest → netbox-selab
─────────────────────────────────────────────────────────────
Input:  device facts object (from Discovery)

Calls:
  POST /api/dcim/devices/     → create device record
  POST /api/ipam/ip-addresses/ → assign management IP

Output: {
  "netbox_device_id": 142,
  "netbox_ip_id": 89,
  "status": "created"        ← or "updated" if record existed
}

                        │
                        ▼

REGISTER — SERVICENOW CMDB  ← genericAdapterRequest → ServiceNow
─────────────────────────────────────────────────────────────
Input:  device facts object (from Discovery)

Calls:
  POST /api/now/table/cmdb_ci_netgear  → create/update CI

Output: {
  "snow_ci_sys_id": "abc123def456",
  "status": "created"        ← or "updated" if CI existed
}

                        │
                        ▼

VERIFY                  ← genericAdapterRequest → netbox-selab + ServiceNow
─────────────────────────────────────────────────────────────
Input:  { hostname, mgmt_ip, netbox_device_id, snow_ci_sys_id }

Calls:
  GET /api/dcim/devices/?name={hostname}           → NetBox record check
  GET /api/now/table/cmdb_ci_netgear?name={hostname} → ServiceNow CI check
  ping {mgmt_ip}                                   → reachability

Output: {
  "netbox_verified": true,
  "servicenow_verified": true,
  "ping_verified": true,
  "status": "pass"           ← or "partial" if any check fails
}

                        │
                        ▼

ORCHESTRATOR — CLOSE OUT  ← genericAdapterRequest → ServiceNow
─────────────────────────────────────────────────────────────
Aggregates per-device results into batch report:

{
  "change_ticket": "CHG0012345",
  "total": 2,
  "succeeded": 1,
  "failed": 1,
  "devices": [
    {
      "hostname": "NYC-RTR-01",
      "mgmt_ip": "10.0.0.1",
      "netbox_device_id": 142,
      "snow_ci_sys_id": "abc123def456",
      "verify_status": "pass",
      "overall_status": "onboarded"
    },
    {
      "hostname": null,
      "mgmt_ip": "10.0.0.2",
      "error": "SSH timeout",
      "overall_status": "failed"
    }
  ]
}

PATCH /api/now/table/change_request/CHG0012345
  → work_notes = batch report summary
  → state = "closed_complete" (if all pass) / "closed_incomplete" (if partial)

OUTPUT (Orchestrator job variable: batch_report)
─────────────────────────────────────────────────────────────
Same structure as above — visible in IAP job output.
```

---

## A. Environment Summary

The platform is a cloud IAP instance with NetBox (`netbox-selab`), ServiceNow (`ServiceNow`), and two IAG gateways (`selab-compute-iag`, `selab-iag-4.4`) all running and online. NetBox and ServiceNow are accessed via `genericAdapterRequest`. Cisco device SSH is handled via IAG using `runService` (GatewayManager). All platform utility tasks (childJob, makeData, newVariable, query, merge) are available via WorkFlowEngine.

---

## B. Requirements Resolution

| Spec Requirement | Status | Resolution |
|-----------------|--------|------------|
| Connect to Cisco devices via SSH | ✓ | `runService` → `GatewayManager` → `selab-compute-iag` |
| Collect device facts (hostname, model, serial, OS) | ✓ | IAG Python script: `show version` + `show inventory` |
| Create/update device records in NetBox | ✓ | `genericAdapterRequest` → `netbox-selab` (Netbox) |
| Create/update CI in ServiceNow CMDB | ✓ | `genericAdapterRequest` → `ServiceNow` (Servicenow) |
| Update ServiceNow change ticket | ✓ | `genericAdapterRequest` → `ServiceNow` (Servicenow) |
| Post-registration verification | ✓ | Query NetBox + ServiceNow APIs to confirm records exist |
| Per-device evidence report | ✓ | `makeData` task builds report object, output as workflow variable |
| Batch with per-device failure isolation | ✓ | `childJob` with `loopType: parallel`, continue on error |
| SolarWinds monitoring enrollment | ✗ Skipped | Out of scope — deferred to future phase |

---

## C. Design Decisions

| Decision | In This Environment |
|----------|---------------------|
| SSH / device facts | IAG Python script via `selab-compute-iag` — `runService` from GatewayManager |
| NetBox API calls | `genericAdapterRequest` on `netbox-selab` |
| ServiceNow API calls | `genericAdapterRequest` on `ServiceNow` |
| Batch strategy | Parent orchestrator loops over device list using `childJob` with `loopType: parallel`, concurrency 5 |
| Per-device failure isolation | Each device runs in its own childJob; failure flagged, batch continues |
| No reuse | All workflows, templates, and IAG services built fresh |
| Build order | IAG service first → child workflows individually → orchestrator last |

---

## D. Modular Design

Each spec phase becomes an independently testable child workflow. The orchestrator is built last.

```
Spec Phase          → Component
─────────────────────────────────────────────────────────────
Device SSH + facts  → IAG Service: cisco-device-facts
Discovery           → Child Workflow: Device Onboarding - Discovery
NetBox registration → Child Workflow: Device Onboarding - Register NetBox
ServiceNow CMDB     → Child Workflow: Device Onboarding - Register ServiceNow CMDB
Verify              → Child Workflow: Device Onboarding - Verify
Close Out + report  → Tasks inside Orchestrator
Batch orchestration → Parent Workflow: Device Onboarding - Orchestrator
```

---

## E. Component Inventory

| # | Component | Type | Action | Description |
|---|-----------|------|--------|-------------|
| 1 | `cisco-device-facts` | IAG Python Service | Build | SSH to Cisco device, run `show version` + `show inventory`, return hostname, model, serial, OS version |
| 2 | `Device Onboarding - Discovery` | Child Workflow | Build | Call IAG service, validate device reachable and facts collected, output device facts object |
| 3 | `Device Onboarding - Register NetBox` | Child Workflow | Build | Accept device facts, create/update device record + IP address in NetBox via genericAdapterRequest |
| 4 | `Device Onboarding - Register ServiceNow CMDB` | Child Workflow | Build | Accept device facts, create/update CI record in ServiceNow CMDB via genericAdapterRequest |
| 5 | `Device Onboarding - Verify` | Child Workflow | Build | Query NetBox for device record, query ServiceNow for CI, ping management IP — return pass/fail per check |
| 6 | `Device Onboarding - Orchestrator` | Parent Workflow | Build | Accept list of devices + change ticket number, loop calling children 1-5 per device (parallel, concurrency 5), collect per-device results, update ServiceNow change ticket, output batch report |

---

## F. Adapter Mappings

| Component | Task | App (type name) | Adapter Instance | Endpoint |
|-----------|------|-----------------|-----------------|----------|
| Discovery | `runService` | `GatewayManager` | `selab-compute-iag` | IAG `cisco-device-facts` service |
| Register NetBox | `genericAdapterRequest` | `Netbox` | `netbox-selab` | `POST /api/dcim/devices/` / `PATCH /api/dcim/devices/{id}/` |
| Register NetBox (IP) | `genericAdapterRequest` | `Netbox` | `netbox-selab` | `POST /api/ipam/ip-addresses/` |
| Register ServiceNow CMDB | `genericAdapterRequest` | `Servicenow` | `ServiceNow` | `POST /api/now/table/cmdb_ci_netgear` |
| Verify NetBox | `genericAdapterRequest` | `Netbox` | `netbox-selab` | `GET /api/dcim/devices/?name={hostname}` |
| Verify ServiceNow | `genericAdapterRequest` | `Servicenow` | `ServiceNow` | `GET /api/now/table/cmdb_ci_netgear?sysparm_query=name={hostname}` |
| Close Out (ticket) | `genericAdapterRequest` | `Servicenow` | `ServiceNow` | `PATCH /api/now/table/change_request/{ticket_id}` |

---

## G. Implementation Plan

Build and test each component in order. Do not build the orchestrator until all child workflows pass independently.

| Step | Component | Build | Test |
|------|-----------|-------|------|
| 1 | `cisco-device-facts` IAG service | Python script: SSH, parse `show version` + `show inventory`, return JSON | Run against a test device, verify facts returned |
| 2 | `Device Onboarding - Discovery` | Child workflow calling IAG service | Run with reachable device → facts returned; run with unreachable device → error captured |
| 3 | `Device Onboarding - Register NetBox` | Child workflow with genericAdapterRequest to NetBox | Run with device facts → verify record appears in NetBox UI |
| 4 | `Device Onboarding - Register ServiceNow CMDB` | Child workflow with genericAdapterRequest to ServiceNow | Run with device facts → verify CI appears in ServiceNow |
| 5 | `Device Onboarding - Verify` | Child workflow querying NetBox + ServiceNow + ping | Run after steps 3+4 → all checks pass |
| 6 | `Device Onboarding - Orchestrator` | Parent workflow looping over device list, calling children, collecting results, closing ticket | Run with 2-3 test devices including one unreachable — verify report and ticket update |

---

## H. Acceptance Criteria → Tests

| Acceptance Criterion | How to Verify |
|---------------------|---------------|
| Hostname, IP, model, serial, OS collected per device | Run Discovery child workflow; inspect job output for all five fields |
| Device record in NetBox with correct data | Run Register NetBox child workflow; query NetBox API or UI |
| CI in ServiceNow CMDB with matching facts | Run Register ServiceNow child workflow; query ServiceNow CMDB |
| Verify step confirms records exist | Run Verify child workflow after registration; all checks return pass |
| Unreachable devices flagged, batch continues | Run Orchestrator with one bad IP in list; other devices complete successfully |
| Per-device evidence report generated | Inspect Orchestrator job output variable for report array |
| ServiceNow change ticket updated on completion | Inspect change ticket in ServiceNow after Orchestrator completes |
