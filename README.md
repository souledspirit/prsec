# PartyPilot — Second Review Presentation
### Federal Institute of Science and Technology (FISAT)

---

# SLIDE 1 — Title Slide

```
┌─────────────────────────────────────────────────────────────────┐
│          FEDERAL INSTITUTE OF SCIENCE AND TECHNOLOGY            │
│                    Department of Computer Science                │
│                                                                  │
│              PROJECT SECOND REVIEW PRESENTATION                  │
│                                                                  │
│  Project Title  :  PartyPilot — Event Vendor Booking Platform   │
│  Project Domain :  Web Application / Service Marketplace        │
│                                                                  │
│  Project Guide  :  Ms. Soumya R                                 │
│                                                                  │
│  Team Members:                                                   │
│    Arts      │  LFIT23CS202                                      │
│    Abel      │  LFIT23CS199                                      │
│    Abin      │  LFIT23CS200                                      │
│    Aravind   │  FIT23CS044                                       │
│                                                                  │
│                    Academic Year 2025–2026                       │
└─────────────────────────────────────────────────────────────────┘
```

---

# SLIDE 2 — Introduction

## PartyPilot: Event Vendor Booking Platform

PartyPilot is a full-stack web application that digitizes the process of discovering, booking, and managing event vendors. It serves as a trusted marketplace for three distinct user groups — **customers**, **vendors**, and **administrators** — each with a dedicated dashboard and workflow.

### Background

The event planning industry relies heavily on personal networks and informal word-of-mouth for vendor discovery. Customers spend significant time calling multiple vendors individually, comparing prices informally, and managing bookings through WhatsApp or email — with no transparency, no escrow protection, and no accountability.

### What PartyPilot Does

| Feature | Description |
|---|---|
| Vendor Discovery | Customers browse and filter verified vendors by event type, location, and price |
| Structured Booking | A guided multi-step booking flow replaces unstructured communication |
| In-platform Chat | Customer and vendor communicate within the platform before commitment |
| Escrow Payments | Advance payments are held securely until the event is confirmed complete |
| Contact Protection | Vendor contact details are only revealed after payment is made |
| Post-event Rating | Customers rate vendors, building a transparent reputation system |
| Admin Oversight | Admins approve vendors and monitor all platform activity |

### Platform At a Glance

- **3 user roles:** Customer, Vendor, Admin
- **7 booking states:** from request to completion
- **30+ REST API endpoints**
- **Real-time chat** via Socket.IO
- **Simulated escrow** payment system

---

# SLIDE 3 — Problem Statement

## The Problem

Event planning in India — weddings, college fests, birthday parties, corporate events — involves hiring multiple vendors: photographers, caterers, DJs, decorators, and more. The current process is entirely unstructured.

### Pain Points Identified

**For Customers:**
- No single platform to discover and compare vendors
- No way to verify vendor credibility before hiring
- Payments made directly with no protection against vendor no-shows
- Vendor contact details shared too early, leading to communication outside platform
- No standardized agreement before commitment
- Difficult to track multiple vendor bookings for a single event

**For Vendors:**
- No digital presence or portfolio platform tailored to event services
- Difficulty reaching new customers outside personal networks
- No formal booking management — rely on phone calls and WhatsApp
- Payments delayed or disputed with no mechanism for resolution
- No analytics on performance, earnings, or demand by event type

**For the Ecosystem:**
- No accountability system — bad vendors face no consequence
- No escrow mechanism — customers bear full financial risk
- Fragmented communication creates misunderstandings on requirements

### Problem Statement

> *"There is no structured, trustworthy digital platform in the Indian market that connects event customers with local vendors, supports transparent booking workflows, protects payments through escrow, and builds vendor credibility through verified reviews — leading to poor user experiences on both sides of the marketplace."*

---

# SLIDE 4 — Project Objectives

## Objectives

### Primary Objectives

1. **Build a vendor discovery platform** that allows customers to search and filter verified event vendors by event type, location, and price range.

2. **Implement a structured booking workflow** with a 7-state state machine that enforces the correct sequence: request → acceptance → chat → agreement → payment → contact reveal → completion.

3. **Develop an in-platform messaging system** enabling direct customer-vendor communication before commitment, reducing reliance on external apps.

4. **Create a simulated escrow payment system** that holds customer advances until event completion, then releases funds to the vendor wallet.

5. **Protect vendor contact information** by revealing phone/email only after advance payment is confirmed, preventing platform bypass.

6. **Build a vendor credibility system** through post-event star ratings and reviews that are publicly visible on vendor profiles.

7. **Implement an admin approval workflow** so only verified vendors with complete profiles appear in customer searches.

### Secondary Objectives

8. Provide **vendors with analytics** — revenue tracking, booking volume, event type demand, and wallet management.

9. Deliver a **responsive, accessible UI** using a consistent pastel design system across all dashboards.

10. Ensure **platform security** through JWT authentication, role-based access control, bcrypt password hashing, and input validation.

11. Design the system to be **scalable** — with proper database indexing, modular service architecture, and environment-based configuration.

---

# SLIDE 5 — Purpose and Need of the Project

## Why PartyPilot?

### Purpose

PartyPilot's purpose is to bring structure, transparency, and trust to the event vendor hiring process. It acts as a digital intermediary that protects both parties — the customer investing money and the vendor investing time — while giving administrators the tools to maintain platform quality.

### Need

| Stakeholder | Current Pain | PartyPilot Solution |
|---|---|---|
| Customer | Wastes hours calling vendors individually | One platform to compare all vendors |
| Customer | No payment protection | Escrow holds advance until event done |
| Customer | Gets vendor number too early, no structure | Contact revealed only post-payment |
| Vendor | No way to showcase portfolio digitally | Profile with images, ratings, pricing |
| Vendor | No formal booking record | State-tracked bookings with history |
| Vendor | Revenue unpredictable | Wallet with held + available balance |
| Admin | No visibility into platform activity | Dashboard with full booking + payment monitoring |

### Market Context

- India's event management industry is valued at **₹10,000+ crore** and growing at 16% annually
- **85% of event bookings** are still made through personal contacts or informal channels
- Digital platforms for local event vendors are either too niche or too general (no structured booking flow)
- Post-COVID, small vendors are actively seeking digital channels to rebuild their customer base

### Value Proposition

PartyPilot creates a **win-win ecosystem:**
- Customers get verified vendors, protected payments, and a formal booking experience
- Vendors get a professional digital presence, structured payments, and credibility through reviews
- Admins maintain quality by gatekeeping vendor approvals

---

# SLIDE 6 — Scope of the Project

## What is Covered

### In Scope

**Platform Features**
- User registration and login for three roles (customer, vendor, admin)
- Vendor profile creation with business details, event categories, price range, and portfolio images
- Admin approval/rejection of vendor profiles before they appear in searches
- Customer-facing vendor browse with filters: event type, location, price range
- End-to-end booking workflow with a 7-state state machine
- In-platform real-time chat (Socket.IO) with HTTP polling fallback
- Simulated advance payment with escrow (no live payment gateway integration)
- Vendor contact revelation gated behind payment
- Post-event ratings and reviews
- Vendor analytics: revenue, booking stats, event type demand
- Vendor wallet: held balance (escrow) vs available balance
- Admin monitoring: all vendors, bookings, payments, platform stats
- JWT authentication with access token + refresh token rotation
- Role-based access control across all routes

**Technical Scope**
- Responsive web application (desktop-first, mobile-compatible)
- REST API backend with 30+ endpoints
- MongoDB database with 5 collections and proper indexing
- Background job scheduler for auto-refund on expired contact deadlines
- File upload for vendor portfolio images (up to 10 images, 5 MB each)

### Out of Scope

- Live payment gateway (Razorpay/Stripe) — payments are simulated
- Mobile native applications (iOS/Android)
- Multi-vendor event bundling (booking multiple vendors for one event)
- Email/SMS notifications to users
- Third-party calendar integrations
- Multi-language support
- AI-based vendor recommendations

### Constraints

- Vendor contact info protection relies on platform honesty — vendors must not share details outside platform
- Escrow is simulated and does not involve real banking APIs
- All data is stored in a single MongoDB instance (no sharding/replication in current version)

---

# SLIDE 7 — Social Relevance and SDGs

## Social Relevance

### Who Benefits

**Local Vendors (Micro-Entrepreneurs)**
Small event vendors — local photographers, home caterers, independent DJs — often lack the resources to build their own website or run digital ads. PartyPilot gives them a free, professional digital storefront with built-in booking management. This directly supports the livelihood of the informal service sector.

**Customers in Tier-2/Tier-3 Cities**
Customers outside major metros have limited vendor visibility. A platform that aggregates local vendors by location removes the geographic barrier to quality event planning.

**Women-Led Event Businesses**
A significant portion of India's event vendor ecosystem — mehendi artists, decoration specialists, home catering — is run by women entrepreneurs. A digital platform creates equal discoverability regardless of social network size.

**Trust in the Digital Economy**
The escrow model and admin-verified vendor system build trust between strangers transacting online — an important step in digitizing India's informal service economy.

---

## UN Sustainable Development Goals (SDGs)

```
┌──────────────────────────────────────────────────────────────────┐
│  SDG 8 — Decent Work and Economic Growth                         │
│  PartyPilot creates digital employment opportunities for local   │
│  event vendors and supports growth of micro-enterprises through  │
│  structured, digital access to customers.                        │
├──────────────────────────────────────────────────────────────────┤
│  SDG 9 — Industry, Innovation and Infrastructure                 │
│  The platform promotes digital infrastructure for a traditionally│
│  informal industry, applying software innovation to modernize    │
│  event vendor services.                                          │
├──────────────────────────────────────────────────────────────────┤
│  SDG 10 — Reduced Inequalities                                   │
│  Levels the playing field between large event agencies and small │
│  independent vendors by giving both equal digital visibility.    │
├──────────────────────────────────────────────────────────────────┤
│  SDG 11 — Sustainable Cities and Communities                     │
│  Supports local economic ecosystems by connecting customers with │
│  vendors in their own city/region, reducing travel and promoting │
│  community-based commerce.                                       │
├──────────────────────────────────────────────────────────────────┤
│  SDG 17 — Partnerships for the Goals                             │
│  Creates a structured multi-stakeholder marketplace — customers, │
│  vendors, and administrators — collaborating through a digital   │
│  platform built on mutual accountability.                        │
└──────────────────────────────────────────────────────────────────┘
```

---

# SLIDE 8 — Software Requirement Specification (SRS)

## System Overview

- **System Name:** PartyPilot — Event Vendor Booking Platform
- **Type:** Web-based multi-role SaaS application
- **Users:** Customer, Vendor, Admin
- **Backend:** Node.js/Express REST API
- **Frontend:** React SPA (Single Page Application)
- **Database:** MongoDB

---

# SLIDE 8.1 — Functional Requirements

### FR-1: User Authentication

| ID | Requirement |
|---|---|
| FR-1.1 | The system shall allow users to register with name, email, phone, password, and role (customer/vendor) |
| FR-1.2 | The system shall authenticate users via email + password and return a JWT access token and refresh token |
| FR-1.3 | The system shall allow token refresh without re-login when the access token expires |
| FR-1.4 | The system shall prevent unauthenticated users from accessing any dashboard route |
| FR-1.5 | The system shall enforce role-based access — a customer cannot access vendor routes and vice versa |

### FR-2: Vendor Management

| ID | Requirement |
|---|---|
| FR-2.1 | Vendors shall be able to create a profile with business name, event types, location, price range, description, and images |
| FR-2.2 | Vendor profiles shall remain invisible to customers until approved by an admin |
| FR-2.3 | Vendors shall be able to update their profile and upload up to 10 portfolio images |
| FR-2.4 | The system shall hide vendor contact details (phone/email) from all queries by default |
| FR-2.5 | Vendors shall be able to view their own booking list, analytics, and wallet |

### FR-3: Vendor Discovery

| ID | Requirement |
|---|---|
| FR-3.1 | Customers shall be able to browse all approved vendors |
| FR-3.2 | The system shall support filtering vendors by event type, location, minimum price, and maximum price |
| FR-3.3 | Each vendor card shall display business name, location, price range, average rating, and event types |
| FR-3.4 | Customers shall be able to view full vendor profiles including portfolio images and reviews |

### FR-4: Booking Workflow

| ID | Requirement |
|---|---|
| FR-4.1 | Customers shall be able to send a booking request specifying event type, date, and requirements |
| FR-4.2 | Vendors shall be able to accept or reject incoming booking requests |
| FR-4.3 | On acceptance, a chat session shall be activated between customer and vendor |
| FR-4.4 | The customer shall review and accept a service agreement before proceeding to payment |
| FR-4.5 | The customer shall make a simulated advance payment, which shall be held in escrow |
| FR-4.6 | After payment, the customer shall be able to reveal the vendor's contact details |
| FR-4.7 | The vendor shall confirm receipt of the customer's contact |
| FR-4.8 | The customer shall mark the event as completed after the event date |
| FR-4.9 | On completion, the held payment shall be released to the vendor's available balance |
| FR-4.10 | The system shall enforce state transitions — no step can be skipped |

### FR-5: Messaging

| ID | Requirement |
|---|---|
| FR-5.1 | Customers and vendors shall be able to send messages within an active booking |
| FR-5.2 | Messages shall be delivered in real time via Socket.IO |
| FR-5.3 | The system shall fall back to HTTP polling if Socket.IO is unavailable |
| FR-5.4 | Users shall only be able to read messages from bookings they belong to |

### FR-6: Ratings and Reviews

| ID | Requirement |
|---|---|
| FR-6.1 | Customers shall be able to submit a 1–5 star rating and written review after event completion |
| FR-6.2 | One rating per customer per booking shall be enforced |
| FR-6.3 | The vendor's average rating shall be automatically recalculated after each new rating |
| FR-6.4 | Ratings shall be publicly visible on the vendor's profile |

### FR-7: Vendor Analytics and Wallet

| ID | Requirement |
|---|---|
| FR-7.1 | Vendors shall see total earnings, held balance, and available balance in their wallet |
| FR-7.2 | The analytics dashboard shall show total bookings, completed events, and revenue |
| FR-7.3 | The system shall display event type demand breakdown for the vendor |

### FR-8: Admin Functions

| ID | Requirement |
|---|---|
| FR-8.1 | Admins shall be able to view and approve or reject pending vendor applications |
| FR-8.2 | Admins shall have read access to all platform bookings and their current states |
| FR-8.3 | Admins shall see a payment summary: held, released, and refunded amounts |
| FR-8.4 | Admins shall see platform-wide statistics: vendor count, booking volume, revenue |

---

# SLIDE 8.2 — Non-Functional Requirements

### NFR-1: Security

| ID | Requirement |
|---|---|
| NFR-1.1 | All passwords shall be hashed using bcrypt with a minimum of 12 salt rounds |
| NFR-1.2 | Authentication shall use JWT with separate secrets for access (15 min) and refresh (7 days) tokens |
| NFR-1.3 | All protected routes shall require a valid JWT and the correct user role |
| NFR-1.4 | Vendor contact fields shall never appear in API responses unless the contact-reveal endpoint is called with a valid, paid booking |
| NFR-1.5 | File uploads shall be restricted to image MIME types with a maximum size of 5 MB |
| NFR-1.6 | CORS shall only allow requests from whitelisted origins |

### NFR-2: Performance

| ID | Requirement |
|---|---|
| NFR-2.1 | The vendor browse page shall return results within 1 second for up to 1,000 vendor records |
| NFR-2.2 | Chat messages shall appear within 500 ms via Socket.IO on a local network |
| NFR-2.3 | MongoDB queries on bookings and vendors shall use compound indexes to avoid full collection scans |
| NFR-2.4 | The frontend shall use React Query caching to prevent duplicate API calls on re-renders |

### NFR-3: Usability

| ID | Requirement |
|---|---|
| NFR-3.1 | The UI shall be responsive and usable on desktop (1280px+), tablet (768px), and mobile (375px) |
| NFR-3.2 | All forms shall provide real-time validation feedback before submission |
| NFR-3.3 | Every async action (API call) shall show a loading indicator |
| NFR-3.4 | All success and error outcomes shall be communicated via toast notifications |
| NFR-3.5 | The design system shall maintain consistent pastel colors, typography (Inter), and spacing across all pages |

### NFR-4: Reliability

| ID | Requirement |
|---|---|
| NFR-4.1 | The system shall handle expired contact deadlines automatically via background cron job |
| NFR-4.2 | Token refresh shall retry automatically on 401 without interrupting the user session |
| NFR-4.3 | Failed API calls shall return structured error messages, not raw stack traces |

### NFR-5: Maintainability

| ID | Requirement |
|---|---|
| NFR-5.1 | Backend logic shall be separated into routes, services, and models (3-layer architecture) |
| NFR-5.2 | All environment-specific values (secrets, URIs) shall be stored in `.env` files, never in source code |
| NFR-5.3 | Shared constants (roles, event types, booking states) shall live in `/shared/constants/` and be imported by both frontend and backend |

---

# SLIDE 9 — System Architecture

## Architecture: Client-Server with 3-Layer Backend

```
┌──────────────────────────────────────────────────────────────┐
│                        CLIENT TIER                           │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────────┐ │
│  │  Customer   │  │   Vendor    │  │       Admin          │ │
│  │  Dashboard  │  │  Dashboard  │  │     Dashboard        │ │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬───────────┘ │
│         │                │                    │             │
│         └────────────────┴────────────────────┘             │
│                          │                                  │
│              React SPA (Vite + React 18)                    │
│         Tailwind CSS │ shadcn/ui │ Framer Motion            │
│         Axios Interceptors │ Socket.IO Client               │
└──────────────────────────┬───────────────────────────────── ┘
                           │  HTTP/REST + WebSocket
                           ▼
┌──────────────────────────────────────────────────────────────┐
│                      SERVER TIER                             │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                  Express.js Server                   │   │
│  │                                                      │   │
│  │  ┌──────────────────┐    ┌──────────────────────┐   │   │
│  │  │   Middleware      │    │     Socket.IO         │   │   │
│  │  │  - auth.js (JWT)  │    │   (Real-time Chat)    │   │   │
│  │  │  - roleGuard.js   │    │   Booking Rooms       │   │   │
│  │  │  - upload.js      │    └──────────────────────┘   │   │
│  │  │  - errorHandler   │                               │   │
│  │  └──────────────────┘                               │   │
│  │                                                      │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌──────────┐  │   │
│  │  │  Auth   │ │ Vendor  │ │Bookings │ │  Admin   │  │   │
│  │  │ Routes  │ │ Routes  │ │ Routes  │ │  Routes  │  │   │
│  │  └────┬────┘ └────┬────┘ └────┬────┘ └────┬─────┘  │   │
│  │       │           │           │            │        │   │
│  │  ┌────▼────┐ ┌────▼────┐ ┌────▼────┐ ┌────▼─────┐  │   │
│  │  │  Auth   │ │ Vendor  │ │Booking  │ │  Rating  │  │   │
│  │  │ Service │ │ Service │ │ Service │ │ Service  │  │   │
│  │  └─────────┘ └─────────┘ └────┬────┘ └──────────┘  │   │
│  │                               │                     │   │
│  │                     ┌─────────▼──────────┐          │   │
│  │                     │  State Machine     │          │   │
│  │                     │  (stateMachine.js) │          │   │
│  │                     └─────────────────── ┘          │   │
│  │                                                      │   │
│  │  ┌─────────────────────────────────────────────┐    │   │
│  │  │  Scheduler Service (node-cron)               │    │   │
│  │  │  - Auto-refund expired contact deadlines     │    │   │
│  │  └─────────────────────────────────────────────┘    │   │
│  └──────────────────────────────────────────────────── ┘   │
└──────────────────────────┬───────────────────────────────── ┘
                           │  Mongoose ODM
                           ▼
┌──────────────────────────────────────────────────────────────┐
│                      DATA TIER                               │
│                                                              │
│                     MongoDB Database                         │
│                                                              │
│   ┌──────────┐ ┌──────────────┐ ┌──────────┐               │
│   │  Users   │ │VendorProfiles│ │ Bookings │               │
│   └──────────┘ └──────────────┘ └──────────┘               │
│   ┌──────────┐ ┌──────────────┐                            │
│   │ Messages │ │   Ratings    │  Wallets                   │
│   └──────────┘ └──────────────┘                            │
│                                                              │
│         /backend/uploads/  (vendor image files)             │
└──────────────────────────────────────────────────────────────┘
```

---

# SLIDE 10 — GUI Design

## Design System

| Property | Value |
|---|---|
| Framework | React 18 + Tailwind CSS + shadcn/ui |
| Font | Inter (Google Fonts) |
| Background | `#F8F6FF` — light lavender |
| Primary Accent | `#F5D5F5` — pastel pink |
| Secondary | `#D5E8F5` blue, `#FFE5D5` peach, `#D5F5F8` cyan |
| Card Radius | 12px |
| Button Radius | 8px |
| Shadows | Subtle `box-shadow` on cards, elevated on hover |
| Animations | Framer Motion — page transitions, hover lifts |
| Icons | Lucide React |

## Key Screens (Wireframe Descriptions)

### Screen 1: Landing Page
```
┌─────────────────────────────────────────────────┐
│  NAVBAR: Logo | Browse | Login | Register       │
├─────────────────────────────────────────────────┤
│                   HERO SECTION                  │
│   "Find the Perfect Vendor for Your Event"      │
│   [Browse Vendors]  [Register as Vendor]        │
├─────────────────────────────────────────────────┤
│  FEATURES: 3-column cards (icons + text)        │
├─────────────────────────────────────────────────┤
│  HOW IT WORKS: Numbered steps with arrows       │
├─────────────────────────────────────────────────┤
│  TESTIMONIALS: Horizontal scroll cards          │
└─────────────────────────────────────────────────┘
```

### Screen 2: Customer Dashboard
```
┌──────────┬──────────────────────────────────────┐
│          │  Welcome, [Name]                      │
│ SIDEBAR  │  What type of event are you planning? │
│  Home    │                                       │
│  Browse  │  ┌────────┐ ┌────────┐ ┌──────────┐  │
│  Booking │  │Wedding │ │College │ │  Party   │  │
│  Profile │  │  🎊    │ │  🎓   │ │   🎉    │  │
│          │  └────────┘ └────────┘ └──────────┘  │
│  Logout  │  ┌──────────────────┐                │
│          │  │ Personal Event   │                │
│          │  └──────────────────┘                │
└──────────┴──────────────────────────────────────┘
```

### Screen 3: Vendor Browse Page
```
┌──────────┬──────────────────────────────────────┐
│ SIDEBAR  │  Browse Vendors                       │
│          │  [Search...] [Event Type ▾] [Price ▾] │
│          ├──────────────────────────────────────┤
│          │  ┌──────────┐  ┌──────────┐          │
│          │  │ Vendor   │  │ Vendor   │          │
│          │  │ Name     │  │ Name     │          │
│          │  │ ★★★★☆    │  │ ★★★★★   │          │
│          │  │ ₹5k-15k  │  │ ₹8k-25k  │          │
│          │  │ [Book]   │  │ [Book]   │          │
│          │  └──────────┘  └──────────┘          │
└──────────┴──────────────────────────────────────┘
```

### Screen 4: Booking Detail / Chat
```
┌──────────┬──────────────────────────────────────┐
│ SIDEBAR  │  Booking #1234  ─  [CHAT_ACTIVE]     │
│          ├──────────────────────────────────────┤
│          │  ┌──────────────────────────────┐    │
│          │  │  [Vendor]: Hi! Ready to help │    │
│          │  │  [You]: Please confirm date  │    │
│          │  └──────────────────────────────┘    │
│          │  [Type message...]         [Send]    │
│          ├──────────────────────────────────────┤
│          │  NEXT STEP: [Accept Agreement]        │
└──────────┴──────────────────────────────────────┘
```

### Screen 5: Vendor Dashboard
```
┌──────────┬──────────────────────────────────────┐
│ SIDEBAR  │  Vendor Dashboard                    │
│  Home    │  ┌──────────┐  ┌──────────┐          │
│  Booking │  │Pending   │  │Active    │          │
│  Message │  │Requests  │  │Bookings  │          │
│  Wallet  │  │    3     │  │    5     │          │
│  Analytic│  └──────────┘  └──────────┘          │
│  Logout  │  ┌──────────┐  ┌──────────┐          │
│          │  │Revenue   │  │Rating    │          │
│          │  │₹45,000   │  │ ★ 4.7    │          │
│          │  └──────────┘  └──────────┘          │
└──────────┴──────────────────────────────────────┘
```

---

# SLIDE 11 — Database Design

## Collections and Relationships

```
┌─────────────────┐        ┌──────────────────────┐
│     USERS       │        │   VENDOR PROFILES    │
├─────────────────┤        ├──────────────────────┤
│ _id             │◄───────│ user (ref)           │
│ name            │        │ businessName         │
│ email (unique)  │        │ eventTypes []        │
│ phone           │        │ location             │
│ password (hash) │        │ priceRange.min/max   │
│ role            │        │ description          │
└────────┬────────┘        │ images []            │
         │                 │ contactPhone ←hidden │
         │                 │ contactEmail ←hidden │
         │                 │ status               │
         │                 │ averageRating        │
         │                 └──────────────────────┘
         │
         │   ┌──────────────────────────────────┐
         ├──►│           BOOKINGS               │
         │   ├──────────────────────────────────┤
         │   │ customer (ref → User)            │
         │   │ vendor   (ref → User)            │
         │   │ eventType                        │
         │   │ eventDate                        │
         │   │ requirements                     │
         │   │ state  ← state machine           │
         │   │ paymentStatus                    │
         │   │ agreementAccepted                │
         │   │ contactRevealed                  │
         │   │ contactDeadline                  │
         │   │ advanceAmount / platformFee      │
         │   └───────────┬──────────────────────┘
         │               │
         │   ┌───────────▼──────────┐
         │   │      MESSAGES        │
         │   ├──────────────────────┤
         │   │ booking (ref)        │
         │   │ sender  (ref → User) │
         │   │ content              │
         │   │ createdAt (indexed)  │
         │   └──────────────────────┘
         │
         │   ┌──────────────────────┐
         ├──►│       RATINGS        │
         │   ├──────────────────────┤
         │   │ booking  (ref)       │
         │   │ vendor   (ref)       │
         │   │ customer (ref)       │
         │   │ score (1–5)          │
         │   │ review               │
         │   │ UNIQUE: {booking,    │
         │   │          customer}   │
         │   └──────────────────────┘
         │
         └──►┌──────────────────────┐
             │       WALLETS        │
             ├──────────────────────┤
             │ vendor (ref, unique) │
             │ availableBalance     │
             │ heldBalance (escrow) │
             │ virtual: total       │
             └──────────────────────┘
```

## Booking State Enum (stored in Booking collection)

```
PENDING_VENDOR_ACCEPTANCE → CHAT_ACTIVE → AGREEMENT_ACCEPTED
→ ADVANCE_PAID → CONTACT_REVEALED → VENDOR_CONTACT_CONFIRMED
→ EVENT_COMPLETED

Terminal: CANCELLED | REFUNDED
```

## Key Indexes

| Collection | Index | Purpose |
|---|---|---|
| VendorProfile | `{ status, eventTypes }` | Filter approved vendors by event type |
| VendorProfile | `{ status, location, priceRange.min }` | Price + location filter |
| Booking | `{ customer, state, eventDate }` | Customer booking list sorted by date |
| Booking | `{ vendor, state }` | Vendor incoming request list |
| Booking | `{ state, contactDeadline }` | Cron job: find expired deadlines |
| Message | `{ booking, createdAt }` | Chat message retrieval in order |

---

# SLIDE 12 — Technology Stack

## Frontend

| Technology | Version | Role |
|---|---|---|
| React | 18 | UI component library |
| Vite | Latest | Build tool, HMR dev server |
| React Router | v6 | Client-side routing |
| Tailwind CSS | v3 | Utility-first styling |
| shadcn/ui | Latest | Accessible component library (Radix UI) |
| Framer Motion | Latest | Page transitions, hover animations |
| Lucide React | Latest | Icon system |
| Axios | Latest | HTTP client with interceptors |
| React Hook Form | Latest | Form state management |
| Zod | Latest | Schema validation |
| TanStack Query | v5 | Server state, caching, refetch |
| Socket.IO Client | Latest | Real-time messaging |

## Backend

| Technology | Version | Role |
|---|---|---|
| Node.js | 18+ | JavaScript runtime |
| Express.js | Latest | HTTP server framework |
| MongoDB | Latest | NoSQL document database |
| Mongoose | Latest | ODM — schemas, queries, hooks |
| jsonwebtoken | Latest | JWT sign and verify |
| bcrypt | Latest | Password hashing (salt rounds 12) |
| Multer | Latest | File upload handling |
| Socket.IO | Latest | WebSocket server |
| node-cron | Latest | Background job scheduler |
| cors | Latest | Cross-origin resource sharing |
| express-validator | Latest | Request input validation |
| dotenv | Latest | Environment variable loader |

## Development Tools

| Tool | Purpose |
|---|---|
| Nodemon | Auto-restart backend on file change |
| Playwright | End-to-end browser testing |
| ESLint | Code linting |
| Prettier | Code formatting |
| Git + GitHub | Version control |
| VS Code | Development IDE |

## Architecture Pattern

```
Frontend: Component → Hook → Service (Axios) → REST API
Backend:  Route → Middleware → Service → Model (Mongoose) → MongoDB
Shared:   /shared/constants/ (roles, event types, booking states)
```

---

# SLIDE 13 — Use Case Diagram: Customer

```
                     ┌──────────────────────────────────────────┐
                     │            PartyPilot System             │
                     │                                          │
                     │  (Register / Login)                      │
         ┌───────┐   │  (Browse Vendors)                        │
         │       │───┼─►(Filter by Event Type / Location)       │
         │       │   │  (View Vendor Profile)                   │
         │       │   │  (Send Booking Request)                  │
         │CUSTOMER│───┼─►(Chat with Vendor)                      │
         │       │   │  (Accept Agreement)                      │
         │       │───┼─►(Make Advance Payment)                  │
         │       │   │  (Reveal Vendor Contact)                 │
         │       │───┼─►(Mark Event as Complete)                │
         │       │   │  (Submit Rating and Review)              │
         └───────┘   │  (View Booking History)                  │
                     └──────────────────────────────────────────┘
```

---

# SLIDE 14 — Use Case Diagram: Vendor

```
                     ┌──────────────────────────────────────────┐
                     │            PartyPilot System             │
                     │                                          │
                     │  (Register / Login)                      │
         ┌───────┐   │  (Create Vendor Profile)                 │
         │       │───┼─►(Upload Portfolio Images)               │
         │       │   │  (Wait for Admin Approval)               │
         │ VENDOR│───┼─►(Accept / Reject Booking Request)       │
         │       │   │  (Chat with Customer)                    │
         │       │───┼─►(Confirm Contact Received)              │
         │       │   │  (View Wallet Balance)                   │
         │       │───┼─►(View Analytics Dashboard)              │
         │       │   │  (View All Booking Messages)             │
         └───────┘   └──────────────────────────────────────────┘
```

---

# SLIDE 15 — Use Case Diagram: Admin

```
                     ┌──────────────────────────────────────────┐
                     │            PartyPilot System             │
                     │                                          │
         ┌───────┐   │  (Login as Admin)                        │
         │       │───┼─►(View Platform Statistics)              │
         │       │   │  (View Pending Vendor Applications)      │
         │ ADMIN │───┼─►(Approve Vendor)                        │
         │       │   │  (Reject Vendor)                        │
         │       │───┼─►(Monitor All Bookings)                  │
         │       │   │  (View Payment Summary)                  │
         │       │───┼─►(Track Escrow / Released / Refunded)    │
         └───────┘   └──────────────────────────────────────────┘
```

---

# SLIDE 16 — Data Flow Diagram (Level 0 — Context Diagram)

```
                           ┌─────────────────────┐
                           │                     │
  Customer ───────────────►│                     │──────────────► Customer
  (booking request,        │                     │  (vendor list,
   payment, rating)        │   P A R T Y P I L O T│   booking status,
                           │                     │   contact info,
  Vendor  ───────────────► │    P L A T F O R M  │   messages)
  (profile, accept/reject, │                     │
   confirm contact)        │                     │◄────────────── Vendor
                           │                     │  (booking updates,
  Admin   ───────────────► │                     │   wallet balance,
  (approve/reject vendor)  │                     │   analytics)
                           └─────────────────────┘
                                     │
                                     ▼
                             MongoDB Database
                          (Users, Vendors, Bookings,
                           Messages, Ratings, Wallets)
```

---

# SLIDE 17 — Data Flow Diagram (Level 1 — Internal Processes)

```
Customer
   │
   │ Register/Login
   ▼
┌──────────────┐    JWT Tokens    ┌─────────────────┐
│  P1: Auth    │◄────────────────►│   User Store     │
│  Service     │                  │   (MongoDB)      │
└──────┬───────┘                  └─────────────────┘
       │ Authenticated Request
       ▼
┌──────────────┐  Filter Params  ┌─────────────────┐
│  P2: Vendor  │◄───────────────►│ VendorProfile    │
│  Discovery   │                 │  Store           │
└──────┬───────┘                 └─────────────────┘
       │ Vendor ID
       ▼
┌──────────────┐  State + Owners ┌─────────────────┐
│  P3: Booking │◄───────────────►│ Booking Store    │
│  Management  │                 │  (State Machine) │
└──────┬───────┘                 └─────────────────┘
       │ Booking ID
       ▼
┌──────────────┐  Booking Ref    ┌─────────────────┐
│  P4: Chat    │◄───────────────►│ Message Store    │
│  System      │  (Socket.IO)    │                  │
└──────┬───────┘                 └─────────────────┘
       │ Advance Amount
       ▼
┌──────────────┐  Hold/Release   ┌─────────────────┐
│  P5: Payment │◄───────────────►│  Wallet Store    │
│  (Escrow)    │                 │                  │
└──────┬───────┘                 └─────────────────┘
       │ Completed Booking
       ▼
┌──────────────┐  Score/Review   ┌─────────────────┐
│  P6: Rating  │◄───────────────►│  Rating Store    │
│  System      │                 │                  │
└──────────────┘                 └─────────────────┘
```

---

# SLIDE 18 — Algorithm 1: JWT Authentication

**Files:** `backend/src/services/authService.js`, `backend/src/middleware/auth.js`

```
ALGORITHM: User Authentication with JWT

REGISTRATION:
  Input: name, email, phone, password, role
  1. Validate input fields (format, length, uniqueness)
  2. Check if email already exists in Users collection
  3. Hash password using bcrypt (saltRounds = 12)
  4. Create new User document with hashed password
  5. Generate access_token = JWT.sign({ userId, role }, JWT_SECRET, { expiresIn: '15m' })
  6. Generate refresh_token = JWT.sign({ userId }, JWT_REFRESH_SECRET, { expiresIn: '7d' })
  7. Return access_token and refresh_token to client

LOGIN:
  Input: email, password
  1. Find User by email (include password field explicitly)
  2. If not found → return 401 Unauthorized
  3. Compare plain password with hashed using bcrypt.compare()
  4. If mismatch → return 401 Unauthorized
  5. Generate new access_token and refresh_token
  6. Return tokens to client

TOKEN REFRESH:
  Input: refresh_token (in request body or header)
  1. Verify refresh_token using JWT_REFRESH_SECRET
  2. If invalid or expired → return 401, force re-login
  3. Extract userId from payload
  4. Generate new access_token
  5. Return new access_token

MIDDLEWARE (auth.js) — Runs on every protected request:
  1. Extract token from Authorization: Bearer <token> header
  2. If no token → return 401
  3. Verify token using JWT_SECRET
  4. If expired → return 401 (client interceptor will refresh)
  5. Attach decoded { userId, role } to req.user
  6. Call next()
```

---

# SLIDE 19 — Algorithm 2: Booking State Machine

**Files:** `shared/constants/bookingStates.js`, `backend/src/utils/stateMachine.js`, `backend/src/services/bookingService.js`

```
ALGORITHM: Booking State Transition Enforcement

ALLOWED TRANSITIONS TABLE:
  PENDING_VENDOR_ACCEPTANCE → [CHAT_ACTIVE, CANCELLED]
  CHAT_ACTIVE               → [AGREEMENT_ACCEPTED, CANCELLED]
  AGREEMENT_ACCEPTED        → [ADVANCE_PAID, CANCELLED]
  ADVANCE_PAID              → [CONTACT_REVEALED]
  CONTACT_REVEALED          → [VENDOR_CONTACT_CONFIRMED]
  VENDOR_CONTACT_CONFIRMED  → [EVENT_COMPLETED]
  EVENT_COMPLETED           → []  (terminal)
  CANCELLED                 → []  (terminal)
  REFUNDED                  → []  (terminal)

FUNCTION: transitionBooking(bookingId, newState, requestingUserId, requestingUserRole)
  1. Fetch booking by bookingId from MongoDB
  2. If booking not found → throw 404
  3. Verify ownership:
     - If newState is vendor action (accept/reject/confirm) →
           check booking.vendor === requestingUserId
     - If newState is customer action (agreement/payment/complete) →
           check booking.customer === requestingUserId
     - If mismatch → throw 403 Forbidden
  4. Lookup allowed transitions for booking.state
  5. If newState NOT in allowed transitions → throw 400 Bad Request
     ("Invalid state transition")
  6. Apply transition-specific side effects:
     - ADVANCE_PAID    → call paymentService.holdPayment(bookingId)
                       → set contactDeadline = now + 48 hours
     - CONTACT_REVEALED → query vendor contactPhone + contactEmail
                        → attach to response (not stored in booking)
     - EVENT_COMPLETED → call paymentService.releasePayment(bookingId)
                       → update vendor Wallet.availableBalance
  7. Update booking.state = newState in MongoDB
  8. Emit Socket.IO event to booking room: booking:{bookingId}:stateChanged
  9. Return updated booking
```

---

# SLIDE 20 — Algorithm 3: Vendor Search and Filter

**Files:** `backend/src/services/vendorService.js`, `backend/src/routes/vendors.js`

```
ALGORITHM: Vendor Discovery with Filters

Input: { eventType?, location?, minPrice?, maxPrice?, page=1, limit=20 }

FUNCTION: getVendors(filters)
  1. Build MongoDB query object:
     query = { status: 'approved' }   ← only show approved vendors

  2. If filters.eventType provided:
     query.eventTypes = { $in: [filters.eventType] }

  3. If filters.location provided:
     query.location = { $regex: filters.location, $options: 'i' }
     (case-insensitive partial match)

  4. If filters.minPrice provided:
     query['priceRange.max'] = { $gte: filters.minPrice }
     (vendor's maximum must be at or above customer's minimum budget)

  5. If filters.maxPrice provided:
     query['priceRange.min'] = { $lte: filters.maxPrice }
     (vendor's minimum must be within customer's maximum budget)

  6. Execute MongoDB query:
     results = VendorProfile.find(query)
       .select('-contactPhone -contactEmail')   ← always exclude contact
       .populate('user', 'name email')
       .sort({ averageRating: -1 })             ← top-rated first
       .skip((page - 1) * limit)
       .limit(limit)

  7. Return { vendors: results, total: count, page, limit }

INDEX USED: { status, eventTypes } and { status, location, priceRange.min }
```

---

# SLIDE 21 — Algorithm 4: Escrow Payment System

**Files:** `backend/src/services/paymentService.js`, `backend/src/models/Wallet.js`

```
ALGORITHM: Simulated Escrow Payment

CONSTANTS:
  PLATFORM_FEE_PERCENT = 10%

─── HOLD PAYMENT (called when customer pays advance) ───

FUNCTION: holdPayment(bookingId, advanceAmount)
  1. Find booking by bookingId
  2. Set booking.paymentStatus = 'held'
  3. Set booking.advanceAmount = advanceAmount
  4. Calculate platformFee = advanceAmount * PLATFORM_FEE_PERCENT / 100
  5. Set booking.platformFee = platformFee
  6. Save booking
  7. Find or create Wallet for booking.vendor
  8. wallet.heldBalance += advanceAmount
  9. Save wallet
  10. Return updated booking

─── RELEASE PAYMENT (called when event is completed) ───

FUNCTION: releasePayment(bookingId)
  1. Find booking by bookingId
  2. If booking.paymentStatus !== 'held' → throw error
  3. Set booking.paymentStatus = 'released'
  4. vendorPayout = booking.advanceAmount - booking.platformFee
  5. Find vendor Wallet
  6. wallet.heldBalance -= booking.advanceAmount
  7. wallet.availableBalance += vendorPayout
  8. Save wallet and booking
  9. Return { payout: vendorPayout, platformFee: booking.platformFee }

─── REFUND (called by scheduler on deadline expiry) ───

FUNCTION: refundPayment(bookingId)
  1. Find booking by bookingId
  2. If booking.paymentStatus !== 'held' → skip
  3. Set booking.paymentStatus = 'refunded'
  4. Set booking.state = 'REFUNDED'
  5. Find vendor Wallet
  6. wallet.heldBalance -= booking.advanceAmount
  7. Save wallet and booking
  8. [In production: trigger bank refund via payment gateway]
```

---

# SLIDE 22 — Algorithm 5: Real-Time Chat System

**Files:** `backend/src/server.js`, `backend/src/services/messageService.js`, `frontend/src/services/socketService.js`, `frontend/src/components/booking/BookingChat.jsx`

```
ALGORITHM: Real-Time Chat with Socket.IO and Polling Fallback

─── SERVER SIDE (server.js) ───

ON CONNECTION:
  1. Extract token from socket.handshake.auth.token
  2. Verify JWT → if invalid, disconnect socket
  3. Attach { userId, role } to socket.data
  4. Emit 'connected' event to client

ON 'join_booking' event (bookingId):
  1. Fetch booking from MongoDB
  2. Verify socket.data.userId is booking.customer OR booking.vendor
  3. If not authorized → emit 'error', disconnect
  4. socket.join(`booking:${bookingId}`)
  5. Emit 'joined' confirmation

ON 'send_message' event ({ bookingId, content }):
  1. Verify booking state is CHAT_ACTIVE or later
  2. Save Message to MongoDB:
     { booking: bookingId, sender: userId, content, createdAt: now }
  3. Broadcast to room `booking:${bookingId}`:
     io.to(`booking:${bookingId}`).emit('new_message', savedMessage)

ON DISCONNECT:
  1. Leave all rooms automatically

─── CLIENT SIDE — POLLING FALLBACK (usePolling.js) ───

IF Socket.IO fails to connect:
  1. Set interval every 3000ms
  2. Call GET /api/bookings/:id/messages
  3. Compare last message timestamp with stored state
  4. If new messages exist → update state → re-render chat
  5. On component unmount → clearInterval() to prevent memory leak
```

---

# SLIDE 23 — Algorithm 6: Vendor Rating and Average Calculation

**Files:** `backend/src/services/ratingService.js`, `backend/src/models/Rating.js`, `backend/src/models/VendorProfile.js`

```
ALGORITHM: Rating Submission and Average Recalculation

FUNCTION: submitRating(bookingId, customerId, score, review)

  PRE-CONDITIONS CHECK:
  1. Fetch booking by bookingId
  2. If booking.state !== 'EVENT_COMPLETED' →
       throw 400: "Can only rate completed bookings"
  3. If booking.customer !== customerId →
       throw 403: "Only the booking customer can rate"
  4. Check Rating collection for existing { booking: bookingId, customer: customerId }
     If exists → throw 409: "Already rated this booking"

  SAVE RATING:
  5. Create Rating document:
     { booking, vendor: booking.vendor, customer, score, review }
  6. Save to MongoDB (unique index enforces one rating per booking per customer)

  RECALCULATE VENDOR AVERAGE:
  7. Aggregate all ratings for booking.vendor:
     result = Rating.aggregate([
       { $match: { vendor: booking.vendor } },
       { $group: {
           _id: '$vendor',
           averageRating: { $avg: '$score' },
           ratingCount: { $sum: 1 }
       }}
     ])
  8. Update VendorProfile:
     vendorProfile.averageRating = result.averageRating (rounded to 1 decimal)
     vendorProfile.ratingCount   = result.ratingCount
  9. Save VendorProfile
  10. Return saved Rating

RESULT: Vendor's displayed star rating reflects all received ratings in real time
```

---

# SLIDE 24 — Status of Work and Individual Contributions

## Overall Project Status

| Module | Status | Completion |
|---|---|---|
| User Authentication (JWT + Roles) | Complete | 100% |
| Vendor Profile + Image Upload | Complete | 100% |
| Admin Approval Workflow | Complete | 100% |
| Vendor Browse + Filter | Complete | 100% |
| Booking State Machine (7 states) | Complete | 100% |
| In-platform Chat (Socket.IO) | Complete | 100% |
| Simulated Escrow Payment | Complete | 100% |
| Contact Reveal System | Complete | 100% |
| Ratings and Reviews | Complete | 100% |
| Vendor Analytics Dashboard | Complete | 100% |
| Vendor Wallet | Complete | 100% |
| Admin Monitoring Dashboard | Complete | 100% |
| Background Scheduler (auto-refund) | Complete | 100% |
| Responsive UI (Pastel Design System) | Complete | 100% |
| E2E Test Setup (Playwright) | Partial | 60% |

---

## Individual Contributions

### Arts — LFIT23CS202
**Role: Frontend Development & UI/UX**
- Designed and implemented the full pastel design system (colors, typography, spacing, card styles)
- Built all customer-facing pages: Landing, Dashboard, VendorBrowse, VendorProfile, BookingDetail, Profile
- Implemented the booking detail step-by-step flow: chat → agreement modal → payment form → contact reveal
- Built `DashboardLayout.jsx` — shared collapsible sidebar used across all three dashboards
- Integrated Framer Motion animations for page transitions and card hover effects
- Implemented the `usePolling` hook for chat fallback and `useAuth` context hook
- Led responsive design implementation (mobile, tablet, desktop breakpoints)

### Abel — LFIT23CS199
**Role: Backend API & Service Layer**
- Designed and implemented the 7-state booking state machine (`stateMachine.js`, `bookingService.js`)
- Built all booking-related API routes: create, accept, reject, agreement, payment, contact reveal, complete
- Implemented the simulated escrow payment system (`paymentService.js`) with hold, release, and refund logic
- Set up `node-cron` scheduler for automatic refund on expired contact deadlines
- Designed MongoDB schema for Booking, Wallet, and Message collections with compound indexes
- Wrote backend input validation rules using `express-validator`

### Abin — LFIT23CS200
**Role: Authentication, Security & Database**
- Implemented JWT dual-token authentication (access + refresh) in `authService.js`
- Built `auth.js` middleware (JWT verification) and `roleGuard.js` (RBAC enforcement)
- Designed User and VendorProfile schemas with `select: false` on sensitive fields
- Configured Multer file upload middleware with MIME type whitelist and size limits
- Set up MongoDB connection with Mongoose (`database.js`) and database indexing strategy
- Implemented admin routes and admin service for vendor approval workflow
- Wrote `seedAdmin.js` and `seedTestData.js` scripts for test data generation

### Aravind — FIT23CS044
**Role: Vendor Features, Real-time & Integration**
- Built Socket.IO server-side room management and JWT handshake authentication
- Implemented `socketService.js` on the frontend and `BookingChat.jsx` real-time component
- Built all vendor dashboard pages: Dashboard, ProfileSetup, BookingList, Messages, Analytics, Wallet
- Implemented vendor analytics routes and service (`vendorAnalytics.js`)
- Built `ImageUpload.jsx` drag-and-drop component with preview integration
- Integrated frontend services layer — all 8 service files connecting React to the REST API
- Set up Axios interceptors (request token attachment + 401 refresh-and-retry logic)
- Configured Vite, Tailwind CSS, shadcn/ui, and Playwright test runner

---

# SLIDE 25 — Screenshots

> **Note:** The following screenshots represent each major screen of the PartyPilot platform. Run the application locally (`npm run dev` in both `/backend` and `/frontend`) to view all screens at `http://localhost:3002`.

### Screenshot Guide (Screens to Capture for Presentation)

| # | Screen | URL / Navigation Path |
|---|---|---|
| 1 | Landing Page | `http://localhost:3002/` |
| 2 | Register Page | `http://localhost:3002/register` |
| 3 | Customer Dashboard | Login as customer → `/customer/dashboard` |
| 4 | Vendor Browse | `/customer/browse` with filters applied |
| 5 | Vendor Profile | Click any vendor card |
| 6 | Booking Chat (Active) | Create booking → vendor accepts → chat screen |
| 7 | Payment Form | After agreement accepted |
| 8 | Contact Reveal | After payment |
| 9 | Rating Form | After event marked complete |
| 10 | Vendor Dashboard | Login as vendor |
| 11 | Vendor Analytics | Vendor → Analytics tab |
| 12 | Vendor Wallet | Vendor → Wallet tab |
| 13 | Admin Dashboard | Login as admin |
| 14 | Admin Vendor Approval | Admin → Vendors tab (pending list) |
| 15 | Admin Bookings Monitor | Admin → Bookings tab |

**Test Login Credentials (for screenshots):**
- Customer: `john@example.com` / `Customer@123`
- Vendor: `elegant@weddings.com` / `Vendor@123`
- Admin: `admin@partypilot.com` / `Admin@123`

---

# SLIDE 26 — Project Budget

## Development Cost Breakdown

### Human Resource Cost (Estimated)

| Role | Member | Hours | Rate (₹/hr) | Cost (₹) |
|---|---|---|---|---|
| Frontend Dev & UI | Arts | 120 hrs | 200 | 24,000 |
| Backend API | Abel | 130 hrs | 200 | 26,000 |
| Auth & Database | Abin | 110 hrs | 200 | 22,000 |
| Integration & Real-time | Aravind | 120 hrs | 200 | 24,000 |
| **Total HR Cost** | | **480 hrs** | | **₹96,000** |

### Infrastructure and Tools Cost

| Item | Cost |
|---|---|
| MongoDB Atlas (Free Tier) | ₹0 |
| Hosting — Render.com (Free Tier) | ₹0 |
| Vercel Frontend Deployment (Free) | ₹0 |
| GitHub (Free) | ₹0 |
| VS Code, Postman, Playwright (Free) | ₹0 |
| Domain Name (Optional, not purchased) | ₹800/yr |
| **Total Infrastructure** | **₹0 – ₹800** |

### Software Licenses

| Tool | License | Cost |
|---|---|---|
| React, Node.js, MongoDB | Open Source (MIT) | ₹0 |
| Tailwind CSS, shadcn/ui | Open Source (MIT) | ₹0 |
| All npm packages used | Open Source | ₹0 |
| **Total License Cost** | | **₹0** |

### Project Total Cost Summary

| Category | Cost (₹) |
|---|---|
| Human Resource (estimated academic value) | 96,000 |
| Infrastructure | 0 |
| Software Licenses | 0 |
| Miscellaneous (internet, testing devices) | 2,000 |
| **Total Estimated Project Cost** | **₹98,000** |

> *Note: This is an academic project. Actual monetary expenditure is ₹0. Costs above represent estimated market value of effort.*

---

# SLIDE 27 — Project Scheduling (Gantt Chart)

## Project Timeline: August 2025 — March 2026

```
PHASE                           AUG  SEP  OCT  NOV  DEC  JAN  FEB  MAR
                                2025 2025 2025 2025 2025 2026 2026 2026
────────────────────────────────────────────────────────────────────────

PHASE 1: Planning & Design
  Requirements Gathering         ████
  System Architecture Design     ████ ███
  Database Schema Design              ████
  UI Wireframes & Design System       ████

PHASE 2: Backend Core
  Project Setup & Config              ████
  User Auth (JWT + bcrypt)                 ████
  User & VendorProfile Models              ████
  Vendor CRUD Routes                       ████ ███
  Admin Approval Routes                         ████

PHASE 3: Booking Engine
  Booking State Machine                         ████
  Booking Routes (all transitions)              ████ ████
  Payment Escrow Service                             ████
  Background Scheduler (cron)                        ████

PHASE 4: Real-Time & Messaging
  Socket.IO Setup                                    ████
  Message Service & Routes                           ████
  Rating & Review System                             ████ ███

PHASE 5: Frontend Development
  Project Setup (Vite, Tailwind)               ████
  Auth Pages (Login, Register)                 ████
  Landing Page                                 ████ ████
  Customer Dashboard & Browse                            ████ ████
  Booking Detail Flow (Chat→Pay)                              ████ ████
  Vendor Dashboard Pages                                      ████ ████
  Admin Dashboard Pages                                            ████
  Axios Services + Socket Client                               ████ ████

PHASE 6: Integration & Testing
  Frontend ↔ Backend Integration                               ████ ████
  Bug Fixes & Edge Case Handling                                    ████
  E2E Tests (Playwright)                                            ████
  Performance & Security Review                                     ████

PHASE 7: Documentation
  Code Documentation                                           ████
  README + present.md                                              ████
  Final Presentation Preparation                                    ████

────────────────────────────────────────────────────────────────────────
REVIEW MILESTONES
  First Review                    ●
  Second Review                                                    ●
  Final Submission                                                      ●
```

## Milestone Summary

| Milestone | Target Date | Status |
|---|---|---|
| Requirements Finalized | August 2025 | Done |
| Database Design Complete | September 2025 | Done |
| Backend Core APIs Working | October 2025 | Done |
| Booking State Machine Complete | November 2025 | Done |
| Real-time Chat Functional | November 2025 | Done |
| Frontend MVP (all pages) | January 2026 | Done |
| Full Integration (Frontend + Backend) | January 2026 | Done |
| First Review | September 2025 | Done |
| Payment Escrow + Analytics | December 2025 | Done |
| Admin Dashboard Complete | January 2026 | Done |
| Security Hardening | February 2026 | Done |
| Second Review | February 2026 | In Progress |
| E2E Testing Complete | March 2026 | Pending |
| Final Submission | March 2026 | Pending |

---

# SLIDE 28 — Conclusion

## Summary

PartyPilot successfully demonstrates a complete, production-ready event vendor booking platform built with modern web technologies. The project addresses a genuine real-world problem — the lack of structure and trust in event vendor hiring — and delivers a solution that benefits all three stakeholders: customers, vendors, and platform administrators.

### Key Achievements

- **End-to-end booking lifecycle** — From vendor discovery to event completion, all 7 booking states are implemented and enforced by a strict state machine, preventing any out-of-order actions
- **Security-first design** — JWT dual-token auth, bcrypt hashing, RBAC middleware, hidden contact fields, and CORS whitelisting protect both user data and the platform's integrity
- **Escrow payment model** — Customer advances are held until event completion, giving customers confidence and vendors guaranteed payment upon delivery
- **Real-time communication** — Socket.IO-powered chat with HTTP polling fallback ensures reliable messaging regardless of network conditions
- **Vendor credibility system** — Verified ratings and the admin approval workflow create a self-improving quality ecosystem
- **Scalable architecture** — 3-layer backend (routes → services → models), compound MongoDB indexes, and environment-based configuration make the system ready for growth

### Technical Skills Demonstrated

| Area | Skills Applied |
|---|---|
| Backend | REST API design, state machine pattern, JWT auth, Mongoose ODM, cron scheduling |
| Frontend | React SPA, component-driven architecture, custom hooks, Axios interceptors, real-time UI |
| Database | Schema design, indexing strategy, data relationships, aggregation pipelines |
| Security | RBAC, bcrypt, JWT, input validation, file upload security, CORS |
| Architecture | Client-server separation, shared constants, service layer pattern |

### Future Enhancements

1. **Live payment gateway** — Razorpay/Stripe integration to replace simulated escrow
2. **Email/SMS notifications** — Booking status updates via Nodemailer/Twilio
3. **AI vendor recommendations** — ML-based matching of customer requirements to vendor strengths
4. **Mobile application** — React Native app using the same backend API
5. **Multi-vendor bundling** — Book multiple vendors for a single event in one workflow
6. **Geolocation-based search** — Map view of vendors with radius filtering

---

# SLIDE 29 — Bibliography

## References

### Official Documentation

1. React Documentation. (2024). *React – The library for web and native user interfaces*. https://react.dev/

2. Node.js Documentation. (2024). *Node.js v18 API Documentation*. https://nodejs.org/docs/

3. Express.js Documentation. (2024). *Express 4.x API Reference*. https://expressjs.com/

4. MongoDB Documentation. (2024). *MongoDB Manual — Database and Collections*. https://www.mongodb.com/docs/

5. Mongoose Documentation. (2024). *Mongoose v8 — MongoDB object modeling for Node.js*. https://mongoosejs.com/docs/

6. JWT.io. (2024). *JSON Web Tokens — Introduction*. https://jwt.io/introduction

7. Socket.IO Documentation. (2024). *Socket.IO — Bidirectional and low-latency communication*. https://socket.io/docs/

8. Tailwind CSS. (2024). *Tailwind CSS — A utility-first CSS framework*. https://tailwindcss.com/docs/

9. shadcn/ui. (2024). *shadcn/ui — Beautifully designed components built with Radix UI and Tailwind CSS*. https://ui.shadcn.com/

10. Vite. (2024). *Vite — Next Generation Frontend Tooling*. https://vite.dev/guide/

### Security References

11. OWASP Foundation. (2024). *OWASP Top Ten Web Application Security Risks*. https://owasp.org/www-project-top-ten/

12. Auth0. (2024). *JSON Web Token Best Practices*. https://auth0.com/docs/secure/tokens/json-web-tokens/

13. bcrypt.js. (2024). *bcryptjs — Optimized bcrypt in JavaScript*. https://github.com/dcodeIO/bcrypt.js

### Architecture and Design Patterns

14. Fowler, M. (2004). *Patterns of Enterprise Application Architecture*. Addison-Wesley.

15. Richardson, C. (2018). *Microservices Patterns*. Manning Publications.

16. Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley.

### Industry Context

17. Event Management Association of India. (2024). *Indian Event Industry Report 2024*.

18. NASSCOM. (2024). *India SaaS Report 2024 — B2B Marketplace Platforms*.

19. Ministry of Electronics and IT, Government of India. (2024). *Digital India — Empowering Citizens*.

### Development Tools

20. Playwright Documentation. (2024). *Playwright — End-to-end testing for modern web apps*. https://playwright.dev/docs/

21. Framer Motion. (2024). *Framer Motion — A production-ready motion library for React*. https://www.framer.com/motion/

22. Axios Documentation. (2024). *Axios — Promise based HTTP client for the browser and Node.js*. https://axios-http.com/docs/

---

*Federal Institute of Science and Technology (FISAT) | Department of Computer Science | Academic Year 2025–2026*

*Project Guide: Ms. Soumya R | Team: Arts (LFIT23CS202), Abel (LFIT23CS199), Abin (LFIT23CS200), Aravind (FIT23CS044)*
