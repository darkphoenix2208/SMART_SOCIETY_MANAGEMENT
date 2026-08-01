# 🏢 CIVIORA (SMS-Aksh) — Smart Society Management & Security Platform

<div align="center">

![CIVIORA Banner](https://img.shields.io/badge/CIVIORA-Smart_Society_Platform-4F46E5?style=for-the-badge&logo=shield&logoColor=white)

[![React 19](https://img.shields.io/badge/React-19.2-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7.2-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.18-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![PostgreSQL / Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com/)
[![Status](https://img.shields.io/badge/Build-Production_Ready-success?style=flat-square)]()
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

**An enterprise-grade, full-stack residential society management, accounting, automated surveillance, and security ecosystem designed for modern gated communities.**

[Explore Portals](#-role-based-portals--feature-matrix) • [System Architecture](#-system-architecture) • [Core Innovations](#-deep-dive-into-core-innovations) • [Database Schema](#-database-architecture-34-tables) • [API Reference](#-rest-api-endpoint-reference) • [Getting Started](#-installation--setup-guide)

---

</div>

## 📖 Executive Summary

Managing a modern residential complex or gated community involves coordinating hundreds of residents, facility staff, security personnel, maintenance vendors, and visitors. Traditional communities rely on fragmented systems—paper logbooks at the security gate, manual billing spreadsheets, WhatsApp groups for announcements, and unorganized physical lost-and-found boxes.

**CIVIORA (SMS-Aksh)** delivers an all-in-one digital operating system for residential societies with strict **Role-Based Access Control (RBAC)** across three interconnected portals:
1. **👑 Admin Command Center**: Financial accounting, billing automation, resident directory, smart surveillance fine management, staff payroll, amenity reservations, and community governance.
2. **🏡 Resident Self-Service Portal**: Instant online maintenance bill payments, one-click visitor pre-approval passes, amenity bookings, grievance ticket tracking, lost-and-found AI matching, emergency SOS, and an intra-society peer-to-peer marketplace.
3. **🛡️ Security Guard Gate Terminal**: High-contrast, touch-optimized terminal for instant pre-approved pass code scanning, walk-in visitor & vehicle logging, package delivery management, domestic staff attendance tracking, and real-time emergency dispatch.

---

## 🏗️ System Architecture

CIVIORA is built using a clean, layered client-server architecture with secure API gateways, rate limiting, and relational database integrity.

```mermaid
graph TB
    subgraph "Client Layer (Frontend SPA - React 19 + Vite)"
        Landing["Landing Page & Auth Gateway"]
        AdminApp["Admin Portal (/admin/*)"]
        ResidentApp["Resident Portal (/resident/*)"]
        SecurityApp["Security Terminal (/security/*)"]
        
        ThemeCtx["ThemeContext (Dark/Light)"]
        VisitorCtx["VisitorContext (Passes & Entry)"]
        MarketCtx["MarketplaceContext"]
        NotifPanel["NotificationPanel Hub"]
    end

    subgraph "API & Middleware Gateway (Node.js + Express :3002)"
        Helmet["Helmet (Security Headers)"]
        Cors["CORS (Env-Gated Origin)"]
        Limiter["Rate Limiter (DoS Defense)"]
        Logger["Winston Request Logger (X-Request-Id)"]
        AuthMid["JWT & Role Authorization Guard"]
        JoiVal["Joi Payload Validation"]
        ErrHandler["Centralized Error Handler"]
    end

    subgraph "Core Backend Services & Algorithms"
        MatchService["Traceback™ AI Matcher (Category/Color/Date Score)"]
        SurvEngine["Surveillance & Fine Automation Engine"]
        StorageService["Multi-Bucket Storage Handler"]
        NotifService["Real-Time Notification Dispatcher"]
    end

    subgraph "Data & Persistence Layer (PostgreSQL / Supabase)"
        AuthDB[("Supabase Auth (Users & JWT)")]
        RelDB[("PostgreSQL (34 Normalized Tables)")]
        Buckets[("Supabase Storage (6 Public Buckets)")]
    end

    Landing --> Helmet
    AdminApp --> Helmet
    ResidentApp --> Helmet
    SecurityApp --> Helmet

    Helmet --> Cors --> Limiter --> Logger --> AuthMid --> JoiVal
    
    JoiVal --> MatchService
    JoiVal --> SurvEngine
    JoiVal --> StorageService
    JoiVal --> NotifService

    MatchService --> RelDB
    SurvEngine --> RelDB
    StorageService --> Buckets
    AuthMid --> AuthDB
    JoiVal --> RelDB
    JoiVal --> ErrHandler
```

---

## 👥 Role-Based Portals & Feature Matrix

| Feature Module | 👑 Admin Portal | 🏡 Resident Portal | 🛡️ Security Portal | Technical Highlights |
|---|:---:|:---:|:---:|---|
| **Authentication & RBAC** | ✅ Full Access | ✅ Self Profile | ✅ Guard Session | JWT + Supabase Auth + Google OAuth |
| **Maintenance Billing & Payments** | ✅ Create / Manage | ✅ Instant Pay (UPI/Card) | ❌ | Automated due dates & late fee engine |
| **Visitor Pre-Approval System** | ✅ Analytics & Logs | ✅ Generate Pass Codes | ✅ 1-Click Code Scanner | Unique `VPA-XXXXXX` time-window codes |
| **Walk-In Visitor & Vehicle Entry** | ✅ Analytics & Export | ❌ | ✅ Fast Touch Entry | Timestamped check-in/out tracking |
| **Package & Delivery Desk** | ✅ Audit History | ✅ Notification Alert | ✅ Courier Entry Desk | Package status: `pending`, `notified`, `collected` |
| **Traceback™ (Lost & Found AI)** | ✅ Claim Moderation | ✅ Report & Claim | ✅ Found Item Registry | Multi-factor weighted similarity scoring |
| **Smart Surveillance & Violations** | ✅ Scan & Issue Fine | ✅ View Fines & Pay | ❌ | Image evidence capture + fine ledger link |
| **Amenity & Asset Booking** | ✅ Asset CRUD & Approve | ✅ Slot Booking | ❌ | Conflict-free calendar slot scheduling |
| **Complaints & Grievance Desk** | ✅ Assign & Resolve | ✅ File & Track | ❌ | Status workflow: `open`, `in-progress`, `closed` |
| **Intra-Society Marketplace** | ✅ Moderate Listings | ✅ Buy / Sell / Rent | ❌ | Peer-to-peer real estate & goods with favorites |
| **Staff & Domestic Attendance** | ✅ Salary & Roster | ✅ View Society Staff | ✅ Photo/Time Clock-In | Timestamped shift logs & attendance status |
| **Emergency SOS Alarms** | ✅ Realtime Alert | ✅ Instant SOS Trigger | ✅ Audible Alarm Terminal | Immediate broadcast for Medical, Fire, Threat |
| **Document Repo & Circulars** | ✅ Upload Bylaws/Notices| ✅ View & Download | ❌ | Multi-category cloud document storage |
| **Global Notification Hub** | ✅ Admin Broadcasts | ✅ Personal Alerts | ✅ Gate Alerts | Dropdown popover with read tracking |

---

## 💡 Deep-Dive into Core Innovations

---

### 1. 🔍 Traceback™ — Algorithmic Lost & Found Intelligence
Finding and claiming lost personal belongings in large societies is often chaotic. **Traceback™** replaces manual inquiries with a mathematically grounded matching engine and a private proof-of-ownership verification workflow:

```mermaid
sequenceDiagram
    autonumber
    actor Resident as Resident (Claimant)
    participant Engine as Traceback Matching Engine
    actor Guard as Security / Finder
    participant DB as PostgreSQL DB
    actor Admin as Society Admin

    Resident->>DB: Reports Lost Item (Category: Electronics, Color: Black, Date)
    Guard->>DB: Reports Found Item (Category: Electronics, Color: Black, Date)
    DB->>Engine: Triggers runMatching(newItem)
    Note over Engine: Calculates Score = Category(+40) + Color(+30) + DateProximity(+30 - 5*daysDiff)
    Engine->>DB: Inserts Match record if Score >= 40%
    DB-->>Resident: Displays "Potential Match Found (Score: 95%)"
    Resident->>DB: Submits Prove Ownership (Hidden serial number, scratch details, private receipt)
    Note over Resident,DB: Proof remains hidden from public view
    Admin->>DB: Reviews private proof in FinderClaimReview
    Admin->>Resident: Confirms ownership & issues Handover Token
    Guard->>Resident: Verifies Token & physically hands over item
```

#### Similarity Scoring Formula:
$$\text{Score} = S_{\text{category}} + S_{\text{color}} + \max\left(0, S_{\text{color}} - \Delta\text{days} \times P_{\text{date}}\right)$$
- **Category Match ($S_{\text{category}}$)**: $40\text{ pts}$ (Mandatory baseline condition)
- **Color Match ($S_{\text{color}}$)**: $30\text{ pts}$ (Normalized case-insensitive match)
- **Date Proximity ($S_{\text{date}}$)**: $\max(0, 30 - 5 \times |\text{Date}_{\text{lost}} - \text{Date}_{\text{found}}|)$

---

### 2. 🎟️ Visitor Pre-Approval & Security Fast-Track Protocol

To eliminate long lines and gate calling delays:
1. **Resident creates pass**: Enters guest name, phone, arrival date, vehicle number, and time slot (e.g., 4:00 PM – 8:00 PM).
2. **Unique Token**: System generates a unique 8-character pass code (`VPA000108`).
3. **Guard Verification**: The visitor shows the code at the gate. The guard inputs it into the `PreApprovedVisitors` interface.
4. **Validation Logic**:
   - Status must be `'active'`.
   - Current server time must fall within the pre-approved visit window.
   - 1-click check-in stamps `entry_time` and sends a real-time notification to the host flat.
5. **Overstay Detection**: The system calculates $\Delta t = \text{Current Time} - \text{Exit Time}$ and alerts security if a visitor overstays.

---

### 3. 📹 Smart Surveillance & Violation Fine Automation

Enforces society parking regulations, sanitation rules, and noise curfews:
1. **Evidence Upload**: Security or Admin captures/uploads a timestamped photo of an infraction.
2. **Fine Computation**: System maps the infraction to configured rules (`FINE_RULES`):
   - **Illegal Parking**: ₹500
   - **Garbage Dumping in Common Areas**: ₹1,000
   - **Late Night Noise Disturbance**: ₹1,500
   - **Unauthorized Commercial Activity**: ₹2,500
3. **Automated Accounting Integration**: The fine is logged in `violations`, appended to the resident's ledger in `fines`, and pushed to the resident's dashboard with photo proof.

---

### 4. 🛒 Intra-Society Marketplace Module

A private, trusted marketplace exclusively for verified society residents:
- **Listing Types**: Properties for Sale / Rent, Pre-owned Furniture, Home Appliances, Parking Slots.
- **Verification Workflow**: Postings can be moderated by society admins (`draft` $\rightarrow$ `pending` $\rightarrow$ `active`).
- **Resident Features**: High-resolution image galleries, property attribute filters (Furnishing, BHK, Area), integrated buyer-seller enquiries, and personal favorites.

---

## 🗄️ Database Architecture (34 Tables)

The database runs on **PostgreSQL** with foreign key constraints, cascading triggers, and enum checks.

```
├── 1. Authentication & Profiles
│   ├── profiles                     (id, email, full_name, phone, role, avatar_url)
│   └── residents                    (id, profile_id, name, flat, phone, email, status)
│
├── 2. Society Configuration
│   ├── society_settings             (name, address, registration_no, total_flats, blocks)
│   ├── maintenance_settings         (monthly_amount, due_date, late_fee, auto_bill_gen)
│   ├── payment_settings             (enable_online, upi, card, net_banking)
│   ├── notification_settings        (bill_reminders, complaints, announcements, alerts)
│   ├── lost_found_settings          (enable_feature, require_approval, pin_expiry)
│   └── expense_categories           (name, budget, created_at)
│
├── 3. Financials & Accounting
│   ├── bills                        (resident_id, month, total_amount, due_date, status)
│   ├── payments                     (bill_id, resident_id, amount, method, transaction_id, status)
│   ├── fines                        (resident_id, reason, amount, status, issued_at, paid_at)
│   └── expenses                     (category, description, amount, date, vendor)
│
├── 4. Gate Security, Visitors & Deliveries
│   ├── visitor_logs                 (visitor_name, phone, flat, purpose, vehicle, check_in, check_out)
│   ├── vehicle_logs                 (vehicle_number, vehicle_type, owner_name, flat, entry, exit)
│   ├── visitor_preapprovals         (resident_id, visitor_name, date, approval_code, status, times)
│   ├── deliveries                   (flat, courier, type, status, date, logged_by)
│   └── emergency_alerts             (type, message, reported_by, status, resolved_at)
│
├── 5. Amenities & Facilities
│   ├── assets                       (name, description, capacity, charges, booking_rules, status)
│   ├── asset_bookings               (asset_id, resident_id, date, time_slot, purpose, status)
│   ├── complaints                   (resident_id, title, description, status, priority)
│   ├── documents                    (name, type, size, file_url, uploaded_by)
│   └── events                       (type, title, message, date, time, location)
│
├── 6. Staff & Committee
│   ├── staff                        (name, role, phone, salary, status, shift)
│   ├── attendance_logs              (staff_id, staff_name, date, check_in, check_out, photo_url)
│   └── committee_members            (resident_id, name, position, phone, email, since)
│
├── 7. Traceback™ (Lost & Found)
│   ├── lost_items                   (reported_by, category, description, color, date_lost, images)
│   ├── found_items                  (reported_by, category, description, color, date_found, images)
│   ├── traceback_matches            (lost_item_id, found_item_id, score, status)
│   └── claims                       (match_id, claimant_id, unique_marks, proof_image_url, claim_token)
│
├── 8. Intra-Society Marketplace
│   ├── listings                     (resident_id, flat_number, type, title, price, bedrooms, status)
│   ├── enquiries                    (listing_id, sender_id, message, created_at)
│   └── favorites                    (resident_id, listing_id, created_at)
│
└── 9. Core System
    ├── violations                   (type, image_url, detected_at, status)
    └── notifications                (user_id, title, message, is_read, created_at)
```

---

## 🌐 REST API Endpoint Reference

### Authentication & Core
| Method | Endpoint | Role | Description |
|---|---|---|---|
| `POST` | `/api/login` | Public | Authenticates credentials and returns JWT + user profile |
| `GET` | `/api/notifications` | Authenticated | Fetches unread and historical notifications for current user |
| `PUT` | `/api/notifications/:id/read` | Authenticated | Marks a specific notification as read |
| `GET` | `/api/health` | Public | Healthcheck and server timestamp |

### Admin Portal Endpoints
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/admin/dashboard` | Aggregated society KPI metrics and recent activity feeds |
| `GET` / `POST` | `/api/admin/residents` | Fetch flat occupancy or register a new resident profile |
| `GET` / `POST` | `/api/admin/bills` | Generate monthly maintenance bills or view pending dues |
| `GET` | `/api/admin/paymentRecords` | Full ledger of completed transactions across payment modes |
| `GET` / `POST` | `/api/admin/expenses` | Log society expenditures against departmental budgets |
| `GET` / `PUT` | `/api/admin/complaints` | Assign grievances to maintenance staff and update status |
| `GET` / `POST` | `/api/admin/assetBooking` | Manage community assets and approve/reject booking requests |
| `POST` | `/api/admin/surveillance` | Upload CCTV violation evidence and generate resident fine |
| `GET` | `/api/admin/visitorAnalytics`| Visitor trends, peak hours, average stay duration, CSV export |
| `GET` / `PUT` | `/api/admin/settings` | Update society profiles, billing rules, and notification flags |

### Resident Portal Endpoints
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/resident/dashboard` | Personalized resident dashboard with dues and active passes |
| `GET` | `/api/resident/bills` | Fetch current and historical maintenance bills |
| `POST` | `/api/resident/bills/pay` | Process simulated maintenance bill payment and generate receipt |
| `GET` / `POST` | `/api/resident/visitorPreApproval` | Generate unique guest pass codes (`VPA...`) and view status |
| `GET` / `POST` | `/api/resident/assetBooking` | Check amenity slot availability and submit reservation |
| `GET` / `POST` | `/api/resident/complaints` | Register a new complaint ticket with photo attachment |
| `GET` / `POST` | `/api/resident/marketplace` | Browse verified society listings or create a new sale/rent post |
| `POST` | `/api/resident/emergency` | Trigger an instant SOS alert broadcast to security and admins |

### Security Portal Endpoints
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/security/dashboard` | Real-time count of active visitors on-premise and pending parcels |
| `POST` | `/api/security/visitor/checkin` | Check in walk-in guest with flat and vehicle details |
| `PUT` | `/api/security/visitor/checkout`| Check out visitor and calculate total visit duration |
| `POST` | `/api/security/preapproved/verify`| Validate guest pass code (`VPA...`) and 1-click check-in |
| `GET` / `POST` | `/api/security/deliveries` | Log incoming courier parcel and trigger flat notification |
| `POST` | `/api/security/attendance/clock` | Record staff clock-in/out with timestamp and photo link |

---

## 🔒 Security & Quality Engineering

- **Defense in Depth**: Express server secured with `helmet` for strict CSP, frameguard, and XSS filtering.
- **DDoS & Brute Force Protection**: Configured `express-rate-limit` to prevent credential stuffing and API abuse.
- **Strict Data Validation**: Incoming requests validated using `joi` schemas before hitting controllers.
- **Audit Logging**: Winston structured logger automatically tags every request with an `X-Request-Id` for traceability.
- **Safe Database Interactions**: Parameterized queries and Supabase Row-Level Security (RLS) support prevent SQL injection.

---

## 🚀 Installation & Setup Guide

### Prerequisites
- **Node.js**: v18.0.0 or higher
- **npm**: v9.0.0 or higher
- **Supabase Account**: (Free tier project for PostgreSQL database and Storage)

---

### Step 1: Clone Repository
```bash
git clone https://github.com/your-username/CIVIORA-SMS.git
cd CIVIORA-SMS/SMS-Aksh-main
```

---

### Step 2: Database Setup (Supabase)
1. Log in to [Supabase](https://supabase.com) and create a new project.
2. Open the **SQL Editor** in Supabase.
3. Open [`DATABASE_SCHEMA_FOR_AI.md`](DATABASE_SCHEMA_FOR_AI.md) and copy the SQL statements from **Section 3** and **Section 4**. Run the query in Supabase.
4. Navigate to **Storage** and create 6 public buckets:
   - `surveillance-images`
   - `lost-found-images`
   - `proof-uploads`
   - `marketplace-images`
   - `attendance-images`
   - `documents`
5. Copy your **Supabase URL**, **Anon Key**, and **Service Role Key** from Project Settings > API.

---

### Step 3: Backend Setup
```bash
cd backend
npm install
```

Create a `.env` file inside `backend/`:
```env
PORT=3002
NODE_ENV=development
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
JWT_SECRET=your-secure-jwt-secret
CORS_ORIGIN=http://localhost:5173
```

Start the backend server:
```bash
npm run dev
# Server will run on http://localhost:3002
```

---

### Step 4: Frontend Setup
```bash
cd ../frontend
npm install
```

Create a `.env` file inside `frontend/`:
```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
VITE_API_BASE_URL=http://localhost:3002/api
```

Start the Vite development server:
```bash
npm run dev
# Frontend will launch on http://localhost:5173
```

---

## 📁 Repository Structure

```
SMS-Aksh-main/
├── backend/
│   ├── config/              # Environment variables, Supabase, CORS & constants
│   ├── controllers/         # Authentication and request handlers
│   ├── middleware/          # JWT Auth, Rate Limiter, Winston Logger, Joi Validation
│   ├── routes/
│   │   ├── admin/           # 20 Dedicated Admin REST endpoints
│   │   ├── resident/        # 14 Resident self-service REST endpoints
│   │   ├── security/        # 8 Gate security REST endpoints
│   │   ├── auth.js          # User authentication routes
│   │   ├── notifications.js # Real-time notification routes
│   │   └── traceback.js     # Lost & Found matching API
│   ├── services/            # Matching algorithm & storage services
│   ├── utils/               # Winston logger & error utilities
│   ├── app.js               # Express application pipeline
│   └── server.js            # Node HTTP server entry point
│
├── frontend/
│   ├── src/
│   │   ├── components/      # UI components (NotificationPanel, Modal, Card, Toast)
│   │   ├── context/         # ThemeContext, VisitorContext, MarketplaceContext
│   │   ├── modules/
│   │   │   └── marketplace/ # Self-contained peer-to-peer Marketplace module
│   │   ├── pages/
│   │   │   ├── LandingPage.jsx      # Public gateway & role-based login
│   │   │   ├── AdminLayout.jsx      # Admin navigation shell
│   │   │   ├── ResidentLayout.jsx   # Resident navigation shell
│   │   │   ├── SecurityLayout.jsx   # Security terminal shell
│   │   │   ├── admin/               # 35 Admin management pages
│   │   │   ├── resident/            # 25 Resident portal pages
│   │   │   └── security/            # 10 Gate security pages
│   │   ├── services/        # Frontend API client services
│   │   ├── styles/          # Design system & dark mode CSS tokens
│   │   ├── App.jsx          # React Router v7 routes & layout configuration
│   │   └── main.jsx         # Application root mount
│
├── DATABASE_SCHEMA_FOR_AI.md         # Full 900+ line SQL schema & reference
├── ARCHITECTURE_DIAGRAMS.md          # Comprehensive Mermaid workflow diagrams
├── VISITOR_PREAPPROVAL_GUIDE.md      # Complete visitor pre-approval documentation
└── ASSET_BOOKING_FEATURE.md          # Amenity booking system documentation
```

---

## 🔮 Future Roadmap

- [ ] **Automated License Plate Recognition (ALPR)**: Direct integration with gate IP cameras for automated boom barrier triggering.
- [ ] **Smart Utility IoT Metering**: Automated water and electricity consumption reading with dynamic bill generation.
- [ ] **Facial Recognition Staff Clock-In**: AI facial verification at security gates for maid, driver, and contractor entries.
- [ ] **Mobile App (React Native)**: Native iOS and Android notifications for gate entry approvals.

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

Made with ❤️ by the **CIVIORA (SMS-Aksh) Engineering Team**

</div>
