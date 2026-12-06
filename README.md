# SocietyOne — Multi-Tenant Residential Society Management Platform

**SocietyOne** is a multi-tenant residential community, finance, security, and operations management platform built with **Laravel 12**. It unifies maintenance billing, Razorpay Test Mode payments, gate visitor verification, complaint tracking, facility bookings, waste collection operations, and role-based governance inside a single tenant-isolated web application.

> **Portfolio Showcase Repository**  
> This repository contains the project overview, architecture highlights, core workflow documentation, and redacted UI screenshots using demo data. The application source code repository remains private.

---

## Key Highlights

- **Strict Multi-Tenant Isolation:** Society-scoped data boundaries across all operational modules, backed by team-scoped RBAC.
- **10 Role-Based Portals:** Tailored workflows and permissions for `Super Admin`, `Society Admin`, `Manager`, `Committee Member`, `Treasurer`, `Accountant`, `Staff`, `Security Guard`, `Security Supervisor`, and `Resident`.
- **Read-Only Super Admin Support Mode:** Audited support sessions allow platform administrators to inspect society state without mutating data, downloading private documents, or exporting records.
- **Immutable Financial & Security Audit Trails:** Separate audit tracking for maintenance billing, payment postings/refunds, visitor gate activity, document access, and administrative changes.

---

## Main Features

- **Society Structure & Onboarding:** Manage buildings, wings, floors, flats, owner/tenant allocations, family members, vehicles, operational staff, and token-based password setup links.
- **Maintenance Billing & Finance:** Versioned billing rules, batch preview and approval lifecycle, automated flat bill generation, Razorpay Test Mode checkout & verified webhooks, payment receipts, refunds, expense approvals, other income, and ledger reports.
- **Gate Security & Visitor Management:** Server-generated visitor gate passes (`VP-XXXXXX`), walk-in intercom/resident app approval, gate check-in/check-out logging, parcel deliveries with hashed pickup codes, vehicle gate logs, shift handovers, and security incident tracking.
- **Helpdesk & Complaints:** Resident ticket filing with attachments, admin/manager triage and staff assignment, public replies vs. internal management notes, status transitions, and resolution history.
- **Community & Facility Operations:** Scheduled notices & announcements with read tracking, meetings, exclusive/shared amenity bookings with slot-locking & approval controls, waste collection runs & issue reporting, document vault with expiry alerts, and in-app notifications.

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
