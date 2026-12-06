# SocietyOne — Multi-Tenant Residential Society Management Platform

**SocietyOne** is a full-featured, multi-tenant residential society, finance, security, and operations management platform built with **Laravel 12**. Beyond billing, visitor management, and complaints, it provides a public marketing website, 10 role-based portals, maker–checker financial controls, vendor & expense workflows, parcel & vehicle gate desks, facility scheduling, waste collection management, a versioned document vault, cross-module analytics, and immutable audit trails.

> **Portfolio Showcase Repository**  
> This repository contains the project overview, complete module & architecture breakdown, workflow documentation, and redacted UI screenshots using demo data. The application source code repository remains private.

---

## Key Highlights

- **Strict Multi-Tenant Isolation:** Society-scoped data boundaries across all modules, enforced with team-scoped RBAC (`spatie/laravel-permission`).
- **10 Role-Based Portals:** Tailored dashboards, navigation, and permissions for `Super Admin`, `Society Admin`, `Manager`, `Committee Member`, `Treasurer`, `Accountant`, `Staff`, `Security Guard`, `Security Supervisor`, and `Resident`.
- **Maker–Checker Financial Controls:** Self-approval prevention on maintenance rules, billing batches, expenses, and payment approvals/verifications.
- **Read-Only Super Admin Support Mode:** Audited support sessions allow platform administrators to troubleshoot any society without modifying data, exporting records, or downloading private documents.
- **Immutable Audit Trails:** Dedicated audit logging across financial postings, maintenance billing, document access, gate security activity, and administrative changes.

---

## Complete Platform Modules & Features

### 1. Public Website & Token-Based Onboarding
- **Public Marketing Pages:** Dedicated Home, About, Features, Contact, Privacy Policy, and Terms & Conditions pages.
- **Secure Onboarding & Auth:** No open public sign-ups; accounts are provisioned by administrators with single-use **Set Password** / **Reset Password** email links and profile/password self-service.

### 2. Multi-Tenant Governance & Society Structure
- **Super Admin Console:** Onboard new societies, manage platform-wide settings, and enter/exit audited read-only Support Mode.
- **Society Users & Roles:** Create and manage role accounts (`Manager`, `Committee Member`, `Treasurer`, `Accountant`, `Security Guard`, `Security Supervisor`), switch roles, toggle status, and reissue onboarding links.
- **Buildings, Floors & Flats:** Manage hierarchical society structure, flat types/areas, and occupancy status.
- **Resident Lifecycle:** Owner/tenant flat allocations, move-out tracking, family member records, registered resident vehicles, and KYC document verification.
- **Operational Staff & Tasks:** Staff profiles, staff document uploads/verification, status management, and assigned task tracking.

### 3. Maintenance Billing, Payments, Expenses & Accounting
- **Maintenance Rules & Billing Batches:** Versioned charge heads (`fixed`, `per_sqft`, `per_bhk`, `one_time`), vacant flat policies, late-fee assessment, batch preview, submit → approve → issue lifecycle, bill adjustments, voiding, and printable invoices.
- **Payments, Razorpay Test Mode & Receipts:** Offline/bank payment recording and verification, Razorpay Test Mode checkout with server-side order creation, HMAC signature verification, idempotent webhook handling, official stamped receipts, allocations, reversals, and refunds.
- **Expense & Vendor Management:** Expense categories, vendor registry, configurable approval matrix, multi-stage submit/approve/return/reject flows, correction approvals, vendor payouts, and invoice downloads.
- **Finance Ledger & Reports:** Society finance dashboard, other income tracking, unified transaction ledger, aging reports, and CSV exports.

### 4. Gate Security, Deliveries, Vehicles & Incidents
- **Visitor Management:** Resident pre-approvals with server-generated `VP-XXXXXX` pass codes, walk-in registration at the gate with resident app or phone/intercom confirmation, live terminal polling/search, and check-in/check-out tracking.
- **Delivery & Parcel Desk:** Resident parcel pre-announcements, gate parcel intake, **hashed pickup code** verification, handover/return tracking, and exports.
- **Vehicle Gate & Shift Handovers:** Resident and visitor vehicle entry/exit logs, guard shift start/end logs, handover acknowledgements, and a unified **Real-Time Security Gate Feed**.
- **Security Incidents & Emergency Directory:** Incident reporting, investigation updates, escalation, resolution with evidence attachments, plus an emergency contacts directory for residents and guards.

### 5. Community, Facilities, Waste & Document Hub
- **Helpdesk & Complaints:** Resident ticket filing with attachments, admin/manager triage and staff assignment, public replies vs. internal management notes, soft-delete/restore, and activity history.
- **Notices & Announcements:** Draft/approval/scheduled auto-publishing (`notices:publish-scheduled`), targeted audiences (`Society`, `Resident`, `Staff`, `Security`, `Building`, `Wing`, `Floor`, `Flat`), attachments, and reader reports.
- **Meetings & Amenities:** Meeting scheduling, RSVP, attendance, and minutes upload; exclusive and shared facility bookings with real-time slot availability, approval queues, blackout/closure conflict detection, and booking fees/deposits.
- **Waste & Recycling Management:** Waste categories, collection areas, approved recurring schedules, staff-assigned collection runs, resident special pickup requests, issue reports linked to complaints, waste expense tracking, and analytics exports.
- **Document Hub:** Categorized society and resident document vault with version history, review/publish/archive/restore controls, expiring-document tracking, and role-restricted private/financial access.
- **Notifications, Reports & Audit Logs:** Role-aware in-app notification center (plus optional society email alerts), manual payment reminders, cross-module report exports, and audit log viewer.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Backend** | PHP 8.2+, Laravel 12 (`laravel/framework`), Spatie Laravel Permission (`spatie/laravel-permission`) |
| **Frontend** | Blade Templates, Vite 7, Tailwind CSS 4, Bootstrap 5.3, Bootstrap Icons, Tom Select, Flatpickr, Axios |
| **Payments** | Razorpay PHP SDK (`razorpay/razorpay`), Razorpay Checkout JS (Test Mode guarded with HMAC signature verification) |
| **Database** | MySQL / MariaDB (compatible with PostgreSQL & SQLite via Laravel Eloquent) |
| **Testing & DevOps** | PHPUnit 11, Laravel Sail, Docker (Multi-stage Node 22 + PHP 8.3 Apache) |

---

## Core Workflows & Screenshots

### Overview Dashboard

![Society Admin Dashboard](screenshots/00-society-dashboard.png)
*Society Admin dashboard displaying flat occupancy (0 / 220), open complaints, pending expense approvals, and pending booking approvals.*

---

### 1. Billing & Razorpay Test Payment → Receipt

```text
[Treasurer / Admin] Configure Rule & Issue Billing Batch
        │
        ▼
[Resident] View Issued Maintenance Bill ──▶ Click "Pay Now (Test)"
        │
        ▼
[Razorpay Test Mode] Order Created ──▶ Test Checkout ──▶ Signature & Webhook Verified
        │
        ▼
[System] Bill Balance Updated ──▶ Official Payment Receipt Generated
```

![Treasurer Maintenance Bills and Outstanding](screenshots/01-billing-rule-batch-issue.png)
*Treasurer Maintenance Bills & Outstanding view showing issued bill `INV-202612-0001` (₹3,100.00, Unpaid) with building and status filters.*

![Resident Maintenance Bill Invoice](screenshots/02-resident-maintenance-bill.png)
*Resident Maintenance Bill detail (`#INV-202612-0001`) showing itemized Sinking Fund charges, due date, and printable invoice action.*

![Resident Payments Portal Pay Now Test Button](screenshots/paynowtestbtn.png)
*Resident Payments & Receipts portal displaying the Razorpay Test Mode Active banner and `Pay Now (Test)` button for `INV-202612-0001`.*

![Pay Now Test Mode Modal](screenshots/03-razorpay-test-checkout.png)
*Pay Now (Test Mode) confirmation modal showing bill reference `INV-202612-0001` and ₹3100.00 before launching Razorpay checkout.*

![Razorpay Test Mode Payment Options](screenshots/payment-options.png)
*Razorpay Standard Checkout in Test Mode showing UPI QR, Cards, Netbanking, Wallet, and Pay Later options for ₹3,100.*

![Razorpay Test Mode Transactions Dashboard](screenshots/razorpay-dashboard-transaction.png)
*Razorpay Test Mode Transactions dashboard confirming captured payment `pay_U8opCG1fiOr0hY` (₹3,100.00, `Captured` status) with Test Mode enabled.*

![Confirmed Payment History and Official Receipt](screenshots/04-payment-receipt.png)
*Resident Payments & Receipts history showing confirmed test payment `TEST-PAY-202612-0001`, receipt `TEST-RCP-202612-0001`, and Download Receipt button.*

![Paid Maintenance Invoice Statement](screenshots/afterpaymentreceipt.png)
*Maintenance invoice statement updated to `Status: PAID` with ₹3,100.00 allocated payment and ₹0.00 outstanding balance.*

---

### 2. Visitor Pass → Check-in → Check-out

```text
[Resident] Pre-Approve Visitor ──▶ Server Generates Unique Pass Code
        │
        ▼
[Security Guard] Verify Pass at Visitor Gate Desk ──▶ Record Entry
        │
        ▼
[Security Guard] Record Exit ──▶ Resident Notified & Gate Feed Updated
```

![Resident Pre-Approved Visitor Gate Pass](screenshots/05-visitor-gate-pass.png)
*Resident My Visitors & Gate Passes view showing an approved guest pass (`+2 Guests`, `Wing A - W-702`) with validity window and Share/Cancel actions.*

![Security Gate Terminal Verification](screenshots/06-security-visitor-checkin.png)
*Security Gate Terminal displaying Rapid Visitor Verification and the active expected pre-approval ready for gate entry.*

![Real-Time Security Gate Feed](screenshots/secutritylogs.png)
*Real-Time Security Gate Feed logging visitor entry at East Gate 2 along with the recorded exit time (`10:08 PM`).*

---

### 3. Complaint → Assignment → Resolution

```text
[Resident] Submit Complaint (Category, Location, Attachments)
        │
        ▼
[Society Admin / Manager] Triage, Discuss & Assign to Operational Staff
        │
        ▼
[Assigned Staff / Admin] Update Status & Post Resolution Notes
```

![Resident New Complaint Submission](screenshots/08-resident-complaint-create.png)
*Resident New Complaint form with Electrical category, flat location (`W-702`), subject, detailed description, and attachment upload.*

![Society Admin Complaints Overview](screenshots/admin%20complain%20show%20overview.png)
*Society Admin Complaints Overview table listing Complaint `#1` (`Fan, lights not working`) with status, priority, category, and assignment filters.*

![Society Admin Complaint Triage and Assignment](screenshots/09-admin-complaint-assignment.png)
*Society Admin Complaint `#1` workspace showing attachment preview, resident-admin discussion replies, and Category, Priority, Assigned To, and Status controls.*

![Resident Complaint Discussion View](screenshots/residentcomplain%20live%20chat%20support.png)
*Resident Complaint `#1` detail view showing open status metadata and live discussion thread with management.*

---

### In-App Notifications

![Resident In-App Notifications](screenshots/notifications.png)
*Resident In-App Notifications inbox displaying New Maintenance Bill, Notice, and Waste Report Resolved alerts with All/Unread/Read filters.*
