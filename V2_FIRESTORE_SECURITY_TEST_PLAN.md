# V2 Firestore Security and Migration Test Plan

> Status: preparation only. Do not publish `firestore.rules.v2.draft` to production until the Firebase Emulator or an isolated test project passes these checks.

## 1. Current data baseline

The supplied 2026-12-31 Firestore export recorded area documents W1-W4 with the legacy fields `area_name`, `floors`, and `staff_codes`. The floors were:
- W1: 14F
- W2: 7F, 8F, 9F
- W3: 5F, 6F, 11F, 13F
- W4: 西址, 12F, 15F

The export was a point-in-time snapshot. Re-export the live data before any migration; do not assume current staff assignments match that snapshot.

## 2. Important compatibility checks

- V2 area metadata writes use `area_code`, `area_name`, `active`, `sort_order`, `staff_codes`, `floors`, `support_staff_codes`, timestamps, and `updated_by`.
- The existing main-staff editor updates the existing area document with merge semantics. Confirm legacy fields remain intact.
- Floor writes use the `floors` collection and require `area_id`, `floor_label`, `active`, and `sort_order`.
- Round schedule writes require `end_date` to be present (nullable), as well as recurrence, interval, start date, physician, planned time, weekday, and active.
- Round exception writes include `physician`, `planned_time`, `note`, and `schedule_id` even when some values are blank or null.
- Support request writes include `source_area_id` (nullable), target area, date, status, reason, and staff-code list.
- Audit log writes from the UI include `entity_type`, `entity_id`, `action`, `actor_uid`, and `created_at`; area metadata writes can additionally include `area_id` and `area_code`.

## 3. Required authorization tests

| Actor | Operation | Expected |
|---|---|---|
| Signed-out visitor | Read public area/floor/round/support data | Allowed only for fields intentionally public |
| Signed-out visitor | Create/update/delete any document | Denied |
| Signed-in non-admin | Read public operational data | Allowed only as designed |
| Signed-in non-admin | Read audit logs | Denied |
| Signed-in non-admin | Create/update/delete operational data | Denied |
| Verified allowlisted admin | Create/update valid V2 records | Allowed |
| Unverified allowlisted email | Write operational data | Denied |
| Admin | Delete areas, floors, schedules, exceptions, support requests | Denied |
| Admin | Update or delete audit logs | Denied |
| Admin | Write unknown fields or invalid enum/date/time values | Denied |

## 4. Required functional tests

1. Load the area collection query and floor, round schedule, exception, and support request listeners.
2. Edit a main staff assignment and verify all unrelated area fields are preserved.
3. Add/edit/deactivate/reactivate an area without deleting its history.
4. Add/edit/move/deactivate/reactivate a floor without changing main staff assignments.
5. Create, edit, and deactivate a weekly/biweekly/monthly round schedule.
6. Seed initial W1-W4 schedules twice; the second run must not create duplicates.
7. Create override, cancellation, and extra round exceptions; confirm later recurring dates are unaffected.
8. Create a support request, assign cover staff, and close it; confirm main staff assignments remain unchanged.
9. Verify public cards expose only approved operational fields and never names, employee numbers, patient information, or internal audit details.
10. Confirm every successful mutation creates an immutable audit entry with the authenticated actor UID.

## 5. Deployment gate

Do not deploy the draft until:
- Current production data has been freshly exported and backed up.
- All existing area documents are confirmed compatible with V2 writes.
- Rules compile and all positive/negative tests pass in Firebase Emulator or an isolated Firebase project.
- Publicly readable fields have been reviewed for privacy.
- All five allowlisted accounts have been tested with verified Google sign-in.
- A rollback copy of the currently published Rules has been saved.

## 6. Known limitations

- This document is a test plan, not proof of successful tests.
- The GitHub draft is not the active Firebase Console Rules.
- No Firebase data migration or production Rules deployment is performed by this plan.
