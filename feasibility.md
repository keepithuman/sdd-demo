# Feasibility Assessment: Cisco Device Onboarding

**Date:** 2026-04-03
**Platform:** https://platform-6-aidev.se.itential.io
**Spec:** customer-spec.md (approved, SolarWinds removed from scope)

---

## Decision: FEASIBLE

All required integrations and capabilities are available on the platform. No blockers.

---

## Capability Assessment

| Capability | Status | Resolution |
|-----------|--------|------------|
| Connect to Cisco devices via SSH | ✓ Resolved | IAG — `selab-compute-iag` (RUNNING/ONLINE) |
| Collect device facts (hostname, model, serial, OS) | ✓ Resolved | IAG script: `show version` + `show inventory` |
| Create/update device records in NetBox via API | ✓ Resolved | Adapter: `netbox-selab` (Netbox) — RUNNING/ONLINE |
| Create/update CI records in ServiceNow CMDB via API | ✓ Resolved | Adapter: `ServiceNow` (Servicenow) — RUNNING/ONLINE |
| Update ServiceNow change ticket via API | ✓ Resolved | Adapter: `ServiceNow` — reuse candidate exists |
| Generate per-device onboarding report | ✓ Resolved | Workflow output variable (`makeData` / `newVariable`) |
| Batch orchestration with per-device failure isolation | ✓ Resolved | childJob with `loopType` + per-device status tracking |
| SolarWinds monitoring enrollment | ✗ Skipped | Out of scope — deferred to future phase |

---

## Integration Assessment

| System | Adapter Instance | Type Name | State | Status |
|--------|-----------------|-----------|-------|--------|
| NetBox | `netbox-selab` | `Netbox` | RUNNING / ONLINE | ✓ Ready |
| ServiceNow CMDB | `ServiceNow` | `Servicenow` | RUNNING / ONLINE | ✓ Ready |
| ServiceNow Ticketing | `ServiceNow` | `Servicenow` | RUNNING / ONLINE | ✓ Ready |
| IAG (Cisco SSH) | `selab-compute-iag` | `automationgateway` | RUNNING / ONLINE | ✓ Ready |
| SolarWinds | — | — | Out of scope | ✗ Skipped |

---

## Reuse Opportunities

All components will be built fresh per engineer decision. No reuse.

---

## Summary

| Area | Result |
|------|--------|
| Device SSH / fact collection | ✓ IAG ready |
| NetBox registration | ✓ Adapter ready |
| ServiceNow CMDB + ticketing | ✓ Adapter ready |
| SolarWinds monitoring | ✗ Out of scope (deferred) |
| Batch orchestration | ✓ Platform supports childJob looping |
| Reuse candidates | ✓ ServiceNow CR update, NHC pattern |

**All required capabilities are available. Proceed to Design.**
