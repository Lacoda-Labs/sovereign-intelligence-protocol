---
type: Protocol
title: "SIP tenant lifecycle — signup, onboarding, and account deletion"
description: "Normative states and transitions for joining a Lacoda SI tenant and for deleting one."
tags: [sip, tenant-lifecycle, signup, onboarding, offboarding]
timestamp: 2026-10-26T00:00:00Z
si_schema_version: "1.0"
5D_dimensions: [define, design]
primary_focus_dimensions: [define]
5d_instance_id: si-mvp-platform-2026-06
linked_playbook: 5d-standard-methodology
requirement_id: DEF-SISTUDIO-LIFECYCLE-001
sip_version: 0.0.0-dogfood
---

# Protocol: tenant lifecycle

**SIP status**: normative (draft `0.0.0-dogfood`)  
**Requirement**: `DEF-SISTUDIO-LIFECYCLE-001`  
**Product realization**: one implementation is the Lacoda SI product at https://lacoda.si. Field names in that product may differ. The states in this file are the contract.  
**Not this protocol**: GCP data-plane binding (`DEF-SI-DATAPLANE-001`), enterprise IdP (E9), 5D maturity

A conformant stack implements the states, transitions, and invariants below. Field names may differ. The clocks, the grace duration, the administrator rule, and the non-administrator message may not.

---

## 1. Two clocks

| Clock | Field (Lacoda) | Values |
|-------|----------------|--------|
| Account | `tenants.status` | `active`, `pending_deletion`, `deleted`. Create may pass through `provisioning` or `error` before `active`. |
| Onboarding | `tenants.onboarding.status` | `pending`, `in_progress`, `skipped`, `complete` |

Transitions on one clock do not write the other clock.

---

## 2. Administrator

```text
administrator :=
     role ∈ {owner, admin, administrator}
  OR uid = ownerUid
  OR normalize(email) = normalize(ownerEmail)
  OR normalize(email) ∈ adminEmails
```

`normalize` is trim and lowercase.

The signup that creates the tenant assigns role `owner`.

**Required user-facing string** when a non-administrator attempts deletion, restoration, or signup-recovery of a tenant in grace:

```text
Contact your administrator to proceed.
```

---

## 3. Signup transitions

```text
no account
  ├─ beta form ──────────────► Auth user + catalog + tenant (role owner, account active, onboarding pending)
  ├─ studio email / Google / Apple
  │     └─ new email ────────► Auth user + catalog + tenant (same)
  │     └─ administrator email, account pending_deletion, now < purgeAt
  │                          ► recover (account active, same tenant id, deletion fields cleared)
  │     └─ non-administrator email, account pending_deletion, now < purgeAt
  │                          ► reject with the required string; discard the new Auth user
  └─ any email, account deleted OR now ≥ purgeAt
                             ► new tenant (new id). Do not restore the old tenant.
```

Recovery must not allocate a second tenant id and must not provision a second bucket or database.

---

## 4. Onboarding transitions

```text
pending ──first patch──► in_progress ──► skipped
                              └────────► complete
```

| Rule | Norm |
|------|------|
| Start | A new tenant begins `pending`, except a protected internal tenant (`dogfood` in the Lacoda dogfood stack), which does not prompt. |
| Illegal status | Any value outside the four names is rejected. |
| Terminal prompt | `skipped` and `complete` clear the first-run prompt. A later patch that names `pending` or `in_progress` does not reopen it. |
| Skip meaning | Skip records a product choice. It is not a 5D maturity approval. |

---

## 5. Offboarding transitions

```text
active
  └─ administrator schedules ► pending_deletion
        purgeAt = deletionRequestedAt + 30 × 24 hours
        requesting administrator Auth user deleted when the provider allows it

pending_deletion
  ├─ administrator signs up again, now < purgeAt ► active (recovered)
  ├─ signed-in administrator restores, now < purgeAt ► active (recovered)
  └─ now ≥ purgeAt ► purge ► deleted

deleted
  └─ no transition back to active
```

| Rule | Norm |
|------|------|
| Grace | Exactly 30 × 24 hours from the schedule instant. Not “30 calendar dates” and not a month. |
| Due | `now ≥ purgeAt` is expired. Recovery is refused. Purge is due. |
| Who may schedule or restore | Administrator only. |
| Who may recover by signup | Administrator email only, and only while `now < purgeAt`. |
| During grace | Existing member sessions may continue. The purge date is visible. |
| Purge success | Auth users of that tenant, object storage, and the tenant database are removed. Account status becomes `deleted`. |
| Purge failure | Account stays `pending_deletion`. The error is stored. A later purge retries. Status is not set to `deleted` while cloud resources remain. |
| Protected tenant | The internal dogfood tenant cannot enter `pending_deletion`. |
| Authority | Clients do not write account status. Only the trusted lifecycle service does. |

---

## 6. Invariants (conformance)

| Id | Claim |
|----|--------|
| LC-ADMIN | A non-administrator cannot schedule deletion, restore, or recover by signup. |
| LC-MESSAGE | The non-administrator failure string is exactly `Contact your administrator to proceed.` |
| LC-GRACE | `purgeAt - deletionRequestedAt = 2_592_000_000` milliseconds. |
| LC-RECOVER | Administrator signup with `now < purgeAt` returns the same tenant id and account `active`. |
| LC-EXPIRE | Administrator signup with `now ≥ purgeAt` does not return the deleted tenant id. |
| LC-PURGE | After a successful purge, account status is `deleted` and a second purge is a no-op. |
| LC-CLOCKS | Onboarding skip/complete does not change account status. Scheduling deletion does not change onboarding status. |
| LC-PROTECTED | The protected internal tenant rejects schedule. |

These are lifecycle vectors. They are not orchestrator turn vectors in `conformance/vectors.json`.

---

## 7. Lacoda realization (informative)

| Protocol act | Current entry |
|--------------|----------------|
| Beta signup | `onBetaSignupCreated`, `processBetaSignup` |
| Studio signup bind | `finalizeSiSignup`, `onSiUserCreated` |
| Schedule | `scheduleTenantDeletion` |
| Signed-in restore | `restoreTenant` |
| Signup recovery | `resolveExistingTenant` inside the beta pipeline and `bindUserTenant` |
| Purge | `purgeExpiredTenants` every 24 hours |
| Onboarding | Sovereign store `TenantOnboarding` |

**Last updated**: 2026-10-26
