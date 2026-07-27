# Security Specification for Legacy Barbershop Firestore Rules

## 1. Data Invariants
- `Service`: Read is public or authenticated. Write is restricted to admins or authorized system ops.
- `Appointment`: Read is allowed for client owner or admin. Create is allowed for authenticated users or clients booking for themselves. Update is allowed for client owner (or status changes) and admins.
- `BlockedSlot`: Read is public/authenticated. Write is allowed for admins.
- `User`: Read is owner or admin. Write is owner or admin.
- `Barber`: Read is public/authenticated. Write is admin.

## 2. The "Dirty Dozen" Payloads
1. Unauthorized service creation by non-admin.
2. User updating another user's appointment status to 'completed'.
3. Injecting a 1MB string into appointment `notes`.
4. Client changing appointment `clientId` during update.
5. Creating blockedSlot as non-admin.
6. Spoofing admin user role in client user document creation.
7. Attempting to delete service as regular client.
8. Unauthenticated write to `/users/{userId}`.
9. Injecting illegal characters into document ID path variables.
10. Creating appointment with negative price.
11. Overwriting barber rating to 999.
12. Modifying immutable `createdAt` timestamp on appointment.
