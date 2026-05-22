# Horizon Property Management System

A comprehensive, scalable property and hotel booking management system built with Django. This platform streamlines daily operations, from tenant onboarding and digital leasing to maintenance tracking, automated billing, and detailed reporting.

## Key Features & Modules

### 1. Tenant & Booking Management (`tenants`, `bookings`)
- **Tenant Portal:** Tenants get access to a streamlined portal to overview their lease, make payments, and view important notices.
- **Booking Flow:** Easily track reservations, room assignments, and availability synchronization.
- **Move In / Move Out Inspections:** Automated workflows for staff to handle move-out checklists and refund receipts.

### 2. Contract & E-Signature Management (`contracts`)
- **Digital Leases:** Automatically generate lease agreements.
- **E-Signing:** Seamless built-in signature capture for both staff and tenants.
- **Renewal Tracking:** Proactively prompts tenants near lease expiry via Celery automated reminders.

### 3. Payment & Billing (`payments`)
- **Payment Proof Upload:** Tenants can upload transfer slips or receipts for staff validation.
- **Automated Late Fees & Utilities:** The system seamlessly creates late fee penalties and allocates utility bills.
- **Receipt PDF Generation:** Automatically generates beautifully formatted PDF receipts once a payment proof is verified.

### 4. Maintenance / Ticketing (`maintenance`)
- **Request Submission:** Tenants file maintenance requests directly through their dashboard.
- **Staff Tracking:** Management can assign maintenance tasks to corresponding staff members and track ticket statuses.
- **Escalations:** Important, overdue, or high-priority tickets are escalated and tracked efficiently.

### 5. Advanced Reporting (`reports`)
- **Financial Dashboards:** Views for overall profit and loss margins.
- **Occupancy & Owner Reporting:** Comprehensive insights into property utilization to maximize revenue.
- **Temporary Stay Tracking:** Reporting designed to handle short-term stays alongside standard leasing.

### 6. Notifications & Cron Jobs (`notifications`)
Using Celery and Redis, the platform provides out-of-the-box cron tasks to automate property management workflows end-to-end.

---

## Background Tasks (Celery)
The system is heavily automated to reduce administrative overhead. The following tasks are actively scheduled to run in the background via Celery Beat:

- **Billing & Fees**
  - `process_late_fees` & `create_late_fee_payments`: Identifies overdue rent and automatically assesses late fee penalties.
  - `allocate_utility_bills`: Distributes complex utility costs among relevant rooms/tenants.
  - `send_utility_payment_reminders`: Follow-up reminders for outstanding utility balances.

- **Lease & Rent Lifecycle**
  - `send_rent_reminders`: Sends proactive reminders to tenants regarding upcoming rent.
  - `send_contract_reminders`: Informs tenants when their lease is ready for digital signature or expiring.
  - `detect_rent_increases`: Flags upcoming rent step-up schedules dynamically.

- **Move-Out Operations**
  - `send_move_out_reminders` & `send_final_move_out_warnings`: Streamlines communication for departing tenants.
  - `check_temp_stay_switches`: Evaluates temporary stays vs long-term contract changes.

- **Maintenance Automation**
  - `check_maintenance_overdue` & `escalate_high_priority_tickets`: Keeps track of SLA breaches, escalating to urgent queues.
  - `send_maintenance_updates_to_tenants`: Keeps tenants updated on their ongoing requests.

- **Administrative Automation**
  - `generate_payment_receipts` & `process_pending_receipts`: Batch processes validated payments into formal receipt documents.
  - `sync_room_status`: Audits room inventory statuses to reconcile available capacity.
  - `send_birthday_wishes`: Fosters tenant goodwill with personalized touchpoints.

---

## Admin Panel Features
The Django Admin panel was intentionally customized to function as the primary workstation for staff operators, providing functionalities to:

- View a centralized **Proof Dashboard** to swiftly approve/reject tenant payment uploads.
- Audit the **Maintenance Ticket** queue with specialized filters.
- Re-assign **Rooms** and manage **Property Inventory** in bulk.
- Monitor active **Celery Tasks** and view the raw dispatch outputs for notifications (Email/WhatsApp integrations).

## Tech Stack
- **Framework:** Django & Python
- **Database:** SQLite (default) / PostgreSQL
- **Task Queue:** Celery & Redis
- **Frontend Integration:** Vanilla JS, Bootstrap 5, Custom HTML templates, Chart.js/Canvas for E-signing.

## Setup Instructions

1. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Apply Migrations:**
   ```bash
   python manage.py migrate
   ```
3. **Run Dev Server:**
   ```bash
   python manage.py runserver
   ```
4. **Boot Celery Worker & Beat (requires Redis):**
   ```bash
   celery -A wing_kon_property worker -l info
   celery -A wing_kon_property beat -l info
   ```
