# Kaaryora – Connecting Homes, Empowering Work

<p align="center">
  <strong>An Inclusive Digital Employment & Domestic Services Ecosystem</strong>
  <br />
  Connecting households, empowering domestic workers, and creating opportunities across rural and urban communities.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-Planning%20%26%20Development-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-Web%20%7C%20Mobile-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Architecture-Modular%20Monolith-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Focus-Rural%20%26%20Urban-orange?style=for-the-badge" />
</p>

---

## About Kaaryora

**Kaaryora** is a proposed technology-driven platform that connects households with domestic workers through an accessible, transparent, and intelligent digital ecosystem.

Unlike conventional domestic service booking applications, Kaaryora aims to address both sides of the employment ecosystem. It helps customers discover and hire suitable domestic workers while providing workers with opportunities to find employment, manage bookings, build professional profiles, track earnings, and develop their skills.

The platform is designed for both **rural and urban environments**, with multilingual support, offline-first capabilities, voice-assisted interactions, and low-data accessibility.

Our long-term vision is to transform informal domestic employment into a more organized, accessible, and digitally empowered ecosystem.

### Our Vision

> Making domestic employment accessible, transparent, and opportunity-driven for everyone, regardless of geographical location, language, or internet connectivity.

### Our Mission

- Connect households with suitable and available domestic workers.
- Create more employment opportunities for domestic workers.
- Provide fair and transparent booking and payment systems.
- Bridge the digital divide between rural and urban communities.
- Empower workers with professional identities and career development opportunities.
- Use technology and AI to improve employment discovery and service management.

---

## Table of Contents

- [About Kaaryora](#about-kaaryora)
- [Problem Statement](#problem-statement)
- [Our Solution](#our-solution)
- [Core User Roles](#core-user-roles)
- [Platform Features](#platform-features)
- [First-Come, First-Served Booking System](#first-come-first-served-booking-system)
- [Worker Availability Management](#worker-availability-management)
- [Rural and Urban Accessibility](#rural-and-urban-accessibility)
- [Multilingual and Voice Support](#multilingual-and-voice-support)
- [AI-Powered Features](#ai-powered-features)
- [Worker Career and Community Ecosystem](#worker-career-and-community-ecosystem)
- [Trust, Safety and Security](#trust-safety-and-security)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Repository Structure](#repository-structure)
- [Database Architecture](#database-architecture)
- [API Architecture](#api-architecture)
- [Development Roadmap](#development-roadmap)
- [Minimum Viable Product](#minimum-viable-product)
- [Future Enhancements](#future-enhancements)
- [Security and Privacy](#security-and-privacy)
- [Contributing](#contributing)
- [Project Status](#project-status)
- [License](#license)

---

## Problem Statement

Domestic workers play an important role in households, but finding reliable employment and accessing domestic services can still be challenging.

### Challenges Faced by Customers

- Difficulty finding available and suitable domestic workers.
- Lack of a centralized platform for discovering services.
- Difficulty comparing worker experience and service prices.
- Uncertainty about worker availability.
- Complicated scheduling and booking processes.
- Lack of transparent communication and service records.
- Limited access to trusted service providers.

### Challenges Faced by Domestic Workers

- Dependence on informal employment networks.
- Difficulty discovering new job opportunities.
- Lack of professional identity and employment records.
- Irregular work opportunities and income.
- Difficulty managing schedules and customer requests.
- Limited access to skill development and career advancement.
- Language and technology barriers.
- Limited digital access in rural areas.

### Rural Connectivity Challenges

Many rural users may have limited internet connectivity, basic smartphones, or limited familiarity with digital applications.

A platform designed only for continuous internet connectivity and English-speaking users would exclude many of the people it intends to support.

Kaaryora aims to address these challenges through an inclusive and offline-first architecture.

---

## Our Solution

Kaaryora introduces a unified platform connecting:

| User | Platform Purpose |
|---|---|
| Customers | Discover, compare, and book domestic workers. |
| Domestic Workers | Find employment, manage work, and build professional profiles. |
| Administrators | Manage users, verification, bookings, complaints, and platform operations. |
| Community Partners | Assist with registration, training, and local employment opportunities. |
| Service Agencies | Manage worker profiles and service operations. |

The platform combines:

- Domestic service marketplace.
- Real-time booking and notification system.
- First-Come, First-Served allocation.
- Rural-first offline accessibility.
- Multilingual communication.
- AI-powered employment assistance.
- Worker career development.
- Community employment networking.
- Transparent payment management.
- Administrative analytics.

---

# Core User Roles

## 1. Customer

Customers can discover domestic workers, compare services, submit booking requests, communicate with workers, and manage household service requirements.

### Customer Features

- Customer registration and authentication.
- Personalized customer dashboard.
- Search and discover domestic workers.
- Browse services by category.
- Filter workers by location, availability, experience, and language.
- View professional worker profiles.
- Compare service offerings and prices.
- View worker ratings and reviews.
- Send booking requests.
- Track booking status in real time.
- Receive booking notifications.
- Communicate with workers.
- Manage upcoming appointments.
- Reschedule or cancel bookings.
- Book favourite workers again.
- Manage multiple household addresses.
- View booking history.
- Download service receipts.
- Manage household service schedules.
- Report problems and submit complaints.

## 2. Domestic Worker

Workers receive a dedicated dashboard to manage their professional profiles, availability, employment opportunities, bookings, and earnings.

### Worker Features

- Worker registration and authentication.
- Professional profile creation.
- Profile picture and personal information.
- Service categories and skill selection.
- Experience and work history.
- Preferred service locations.
- Preferred working radius.
- Service pricing management.
- Working days and time slots.
- Online and offline operating modes.
- Available, waitlisted, and booked work statuses.
- Real-time booking notifications.
- Accept or reject booking requests.
- Upcoming appointments.
- Booking history.
- Customer communication.
- Earnings dashboard.
- Payment history.
- Customer reviews and ratings.
- Leave and vacation management.
- Digital work portfolio.
- Skill development resources.
- Worker community access.

## 3. Administrator

The administration panel manages the entire platform.

### Admin Features

- Customer management.
- Worker management.
- Account verification.
- Worker verification requests.
- Service category management.
- Booking management.
- Booking status monitoring.
- User reports and complaints.
- Dispute management.
- Payment monitoring.
- Review moderation.
- Regional service management.
- Language and translation management.
- Notification management.
- Platform analytics.
- Fraud and suspicious activity monitoring.
- Administrative audit logs.

## 4. Community Partners

Community partners can help users access the platform, particularly in rural and underserved areas.

### Community Features

- Assisted customer registration.
- Assisted worker onboarding.
- Local employment announcements.
- Community-based worker groups.
- Skill development programmes.
- Local service discovery assistance.
- Training and employment resources.

Access to personal information and account actions will require appropriate authorization and user consent.

---

# Platform Features

## 1. Advanced Domestic Services Marketplace

Kaaryora will support multiple domestic service categories.

| Category | Services |
|---|---|
| House Cleaning | Daily cleaning, deep cleaning, room cleaning |
| Cooking | Meal preparation, kitchen assistance |
| Laundry | Washing, ironing, folding |
| Housekeeping | General household management |
| Dishwashing | Kitchen cleaning and utensil washing |
| Gardening | Garden maintenance and plant care |
| Childcare | Childcare services with appropriate safeguards |
| Elderly Assistance | Non-clinical daily living assistance |
| Home Assistance | Basic household assistance |
| Pet Care | Basic pet care services |

Additional service categories can be introduced as the platform expands.

### Marketplace Capabilities

- Advanced worker search.
- Service category discovery.
- Location-based search.
- Experience-based filters.
- Language-based preferences.
- Worker profile comparison.
- Favourite worker management.
- Recently viewed profiles.
- Smart worker recommendations.
- Service packages.
- Multiple-worker booking.

## 2. Real-Time Booking System

The booking system is one of the core components of Kaaryora.

Customers can submit booking requests for available workers.

### Booking Capabilities

- Instant service requests.
- Scheduled bookings.
- Recurring bookings.
- Emergency service requests.
- Booking acceptance and rejection.
- Booking expiration.
- Cancellation management.
- Replacement worker suggestions.
- Booking history.
- Customer confirmation.
- Worker confirmation.
- Conflict prevention.
- Multiple-worker coordination.

## 3. Real-Time Notifications

Kaaryora will support event-driven notifications.

| Event | Notification |
|---|---|
| New booking request | Notify eligible workers |
| Booking accepted | Notify customer |
| Booking rejected | Notify customer |
| Booking cancelled | Notify both parties |
| New message | Notify recipient |
| Appointment reminder | Notify customer and worker |
| Service completed | Notify relevant users |
| Payment update | Notify relevant users |

Technologies planned:

- WebSockets.
- Firebase Cloud Messaging.
- Background notification processing.
- SMS notification fallback.

## 4. Real-Time Communication

Customers and workers can communicate through an integrated messaging system.

### Communication Features

- One-to-one messaging.
- Booking-related conversations.
- Message notifications.
- Read receipts.
- Multilingual message support.
- Automatic message translation.
- Basic attachment support.
- Conversation history.

---

# First-Come, First-Served Booking System

Kaaryora will use a **First-Come, First-Served (FCFS)** model as its primary open booking allocation mechanism.

The first eligible worker whose booking acceptance is successfully recorded by the backend receives the booking.

### Booking Workflow

1. Customer selects a service.
2. Customer provides location, date, time, and service requirements.
3. Backend identifies eligible workers.
4. Only workers who are online and available are considered.
5. Eligible workers receive booking notifications.
6. Workers can accept or reject the request.
7. The backend records the first valid acceptance.
8. The winning worker receives the booking.
9. The booking is immediately closed to competing workers.
10. Other notified workers receive an update that the booking is no longer available.
11. The customer receives booking confirmation.

### FCFS Workflow Diagram

```mermaid
flowchart TD
    A[Customer Creates Booking] --> B[Backend Receives Request]
    B --> C[Identify Eligible Workers]
    C --> D[Check Worker Availability]
    D --> E[Send Notifications]
    E --> F[Workers Receive Request]
    F --> G{Worker Accepts?}
    G -->|No| H[Wait for Another Eligible Worker]
    G -->|Yes| I[Atomic Booking Assignment]
    I --> J{Assignment Successful?}
    J -->|Yes| K[Confirm Booking]
    J -->|No| L[Request Already Assigned]
    K --> M[Notify Customer]
    K --> N[Notify Other Workers]
    L --> N
```

### Important FCFS Rules

- Only eligible workers participate.
- Workers must be online and available.
- A booked worker cannot receive another conflicting booking.
- A waitlisted worker cannot receive new booking requests.
- A rejected request does not reserve the worker.
- Only one worker can win a particular booking.
- The backend determines the winning acceptance.
- Competing acceptances must be handled using atomic database transactions.
- Booking status changes must be recorded for auditing.

A configurable request expiration period may be introduced. If no worker accepts, the customer can receive an update and submit another request.

### Two Booking Modes

**Open Booking**

The request is distributed to eligible workers. The first valid acceptance wins.

**Specific Worker Booking**

The customer selects a particular worker, and the request is sent only to that worker.

The open booking mode follows FCFS rules. Specific-worker booking follows the selected worker's availability and acceptance.

---

# Worker Availability Management

Kaaryora separates worker operating mode from application connectivity.

This distinction is especially important for rural users.

## A. Worker Operating Mode

| Mode | Behaviour |
|---|---|
| Online | Worker is accepting new booking requests, subject to work status. |
| Offline | Worker is not accepting new app booking requests. |

## B. Worker Work Status

| Status | Description | New Booking Eligibility |
|---|---|---|
| AVAILABLE | Worker is free and available for work. | Eligible if online |
| WAITLISTED | Worker is already in a managed waiting or assignment queue. | Not eligible |
| BOOKED | Worker has a confirmed active booking. | Not eligible |
 
An offline worker is excluded from new booking allocation regardless of their work status.

### Example Eligibility Rule

```python
def is_worker_eligible(worker):
    return (
        worker.operating_mode == "ONLINE"
        and worker.work_status == "AVAILABLE"
    )
```

The actual assignment must also validate service compatibility, time-slot conflicts, service area, and booking conditions.

### Status Transitions

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE
    AVAILABLE --> BOOKED: Booking accepted
    AVAILABLE --> WAITLISTED: Enters managed waitlist
    WAITLISTED --> AVAILABLE: Removed from waitlist
    BOOKED --> AVAILABLE: Service completed
    AVAILABLE --> OFFLINE: Worker switches offline
    OFFLINE --> AVAILABLE: Worker switches online
```

Operating mode and work status will be stored and managed separately in the final implementation.

### Automatic Status Updates

- When a worker accepts a booking, the backend updates their booking eligibility.
- When the service is completed, availability is recalculated.
- A worker who manually switches offline must remain offline after a service finishes.
- A worker with an existing booking cannot accept an overlapping booking.

The long-term design will support time-slot-based availability, allowing a worker to accept non-overlapping appointments.

---

# Rural and Urban Accessibility

One of Kaaryora's main objectives is to make digital employment accessible to both rural and urban communities.

The application must not assume continuous internet connectivity or high-end smartphones.

## 1. Offline-First Application

Planned capabilities:

- Access previously loaded worker profiles.
- Access cached service categories.
- View saved booking information.
- View cached upcoming appointments.
- Store supported profile changes locally.
- Queue eligible non-critical changes.
- Synchronize queued changes when connectivity returns.
- Display synchronization status.
- Handle synchronization failures.
- Reduce unnecessary network usage.

### Offline Synchronization Architecture

```mermaid
flowchart TD
    A[User Performs Action] --> B{Internet Available?}
    B -->|Yes| C[Send Request to Backend]
    B -->|No| D[Save Supported Action Locally]
    D --> E[Wait for Connectivity]
    E --> F[Internet Restored]
    F --> G[Validate Queued Action]
    G --> H[Synchronize With Backend]
    H --> I[Update Local Data]
```

**Important:** Offline actions cannot be assumed to have succeeded on the server.

Booking requests created offline will enter the booking system only after synchronization. A booking acceptance made offline cannot be treated as confirmed until the backend validates it.

## 2. Rural Connectivity Features

- Low-data mode.
- Lightweight application interface.
- Cached application resources.
- Local data storage.
- Background synchronization where supported.
- SMS notifications.
- Voice-assisted navigation.
- Community-assisted registration.
- Village-level worker discovery.
- Local landmark-based addresses.
- Assisted booking facilities.
- IVR support as a future enhancement.

## 3. Urban Accessibility Features

- Location-based worker discovery.
- Apartment community integration.
- Multiple household addresses.
- Recurring bookings.
- Advanced filters.
- Instant booking notifications.
- Digital receipts.
- Household management.
- Service scheduling.
- Real-time communication.

---

# Multilingual and Voice Support

Language accessibility is a core platform requirement.

Kaaryora will be designed with internationalization support from the beginning.

## Planned Language Support

| Language | Planned Priority |
|---|---|
| English | Initial |
| Tamil | Initial |
| Hindi | Initial |
| Telugu | Expansion |
| Kannada | Expansion |
| Malayalam | Expansion |
| Bengali | Expansion |
| Marathi | Expansion |
| Gujarati | Future |
| Punjabi | Future |
| Urdu | Future |
| Odia | Future |

Additional Indian and regional languages can be introduced.

## Multilingual Features

- Language selection during registration.
- Language selection in profile settings.
- Regional-language user interfaces.
- Translated notifications.
- Translated booking status messages.
- Multilingual customer support.
- Automatic chat translation.
- Voice-to-text interactions.
- Text-to-speech notifications.
- Regional-language AI assistant.

### Example

A customer sends a message in English:

"I need someone for kitchen cleaning tomorrow morning."

A worker who prefers Tamil can receive a translated message.

The worker can reply in Tamil, and the customer can view the translated response in English.

Original messages should remain accessible so that users can check translations and resolve misunderstandings.

---

# AI-Powered Features

Kaaryora will gradually introduce AI features to improve employment discovery, communication, and service management.

## 1. AI Worker Matching

Recommend suitable workers using:

- Service requirements.
- Worker availability.
- Service area.
- Experience.
- Relevant skills.
- Customer preferences.
- Booking compatibility.

The system should explain its recommendations where practical.

## 2. AI Booking Assistant

Customers can describe their requirements using natural language.

Example:

"I need a cleaning worker for my two-bedroom house this Saturday."

The assistant can identify the requested service, extract booking preferences, and help prepare a booking request.

The customer must review and approve the booking before submission.

## 3. AI Worker Career Assistant

A dedicated assistant for domestic workers.

Possible capabilities:

- Work history summaries.
- Earnings insights.
- Skill development recommendations.
- Profile improvement suggestions.
- Training resource discovery.
- Service demand insights.
- Working schedule assistance.

## 4. AI Multilingual Assistant

- Voice-based service discovery.
- Regional-language assistance.
- Message translation.
- Speech-to-text processing.
- Text-to-speech responses.

## 5. AI Analytics and Recommendations

- Service demand analysis.
- Regional employment trends.
- Worker skill demand.
- Booking pattern analysis.
- Customer feedback summaries.
- Suspicious activity identification for human review.

AI must not independently make high-impact employment, verification, or safety decisions without appropriate human oversight.

---

# Worker Career and Community Ecosystem

Kaaryora aims to support workers beyond individual bookings.

## Digital Work Passport

Every worker can build a professional digital identity containing:

- Professional profile.
- Skills and service categories.
- Work experience.
- Completed booking history.
- Training certificates.
- Verified achievements.
- Professional references, where appropriate.

Workers should control which information is publicly visible.

## Worker Growth Features

- Skill development programmes.
- Training resources.
- Certification management.
- Employment history.
- Work portfolio.
- Referral programmes.
- Career assistance.
- Earnings analytics.
- Worker community access.
- Professional profile management.

## Community Employment Exchange

A local employment network connecting:

- Domestic workers.
- Households.
- Worker groups.
- Community organizations.
- Training partners.
- Service agencies.

Workers may voluntarily create community groups and coordinate larger service requests.

---

# Trust, Safety and Security

Safety and trust are essential for a platform connecting people inside private households.

## Worker Protection

- Identity verification with consent.
- Verification status visibility.
- Customer reporting.
- Emergency assistance.
- Trusted contacts.
- Access to booking details before acceptance.
- Transparent customer reviews.
- Dispute reporting.
- Worker support channels.

## Customer Protection

- Verified worker profiles.
- Booking confirmation.
- Transparent service pricing.
- Review and rating system.
- Complaint reporting.
- Cancellation policies.
- Customer support.
- Service history.

## Shared Safety Features

- Two-way rating system.
- Report and block functionality.
- Moderated reviews.
- Booking records.
- Dispute management.
- Privacy-controlled location sharing.
- Suspicious account monitoring.
- Human support escalation.

Verification methods and data collection must follow applicable laws and privacy requirements.

---

# Payments and Financial Transparency

Kaaryora will support transparent service charges and worker earnings.

## Planned Payment Features

- Cash payment recording.
- Online payment integration.
- UPI integration.
- Payment history.
- Digital receipts.
- Refund management.
- Payment dispute reporting.
- Worker earnings dashboard.
- Monthly earnings statements.
- Transparent platform fees.
- Optional customer tips.

### Example Earnings Breakdown

| Description | Amount |
|---|---:|
| Customer service price | ₹500 |
| Illustrative platform fee | ₹25 |
| Worker receives | ₹475 |

The actual fee structure will be decided during product planning.

Workers and customers must see relevant charges before confirming a transaction.

---

# Additional Platform Modules

Kaaryora is intended to grow into a larger employment and domestic services ecosystem.

| Module | Purpose |
|---|---|
| Household Manager | Manage multiple homes, family members, and recurring services. |
| Worker Teams | Coordinate multiple workers for larger jobs. |
| Community Platform | Connect workers within local communities. |
| HomeConnect Business | Support domestic service agencies. |
| HomeConnect Academy | Provide worker training and skill development. |
| HomeConnect Voice | Provide voice and telephone-based access. |
| HomeConnect Assist | AI-powered customer and worker assistance. |
| HomeConnect Teams | Support worker groups and cooperatives. |
| HomeConnect Enterprise | Support apartment associations and residential communities. |
| HomeConnect Insights | Provide administrative and regional analytics. |
| Community Booking Desk | Assist users who do not have convenient digital access. |

### Additional Opportunities

- Digital service agreements.
- Recurring household service packages.
- Family-managed bookings.
- Automatic replacement suggestions.
- Apartment community marketplace.
- Regional employment exchange.
- Worker welfare resources.
- Local training partnerships.
- Demand-to-training recommendations.
- Rural service cluster discovery.

---

# Technology Stack

The following is the proposed technology stack for the initial development.

## Frontend

| Technology | Purpose |
|---|---|
| React | User interface development |
| TypeScript | Type-safe frontend development |
| Vite | Frontend development and build tooling |
| Tailwind CSS | Styling and responsive layouts |
| React Router | Application navigation |
| TanStack Query | API state and server data management |
| i18next | Multilingual support |
| IndexedDB | Offline application data |
| Service Workers | Offline caching and application support |

## Backend

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| FastAPI | Backend framework |
| Pydantic | Request and response validation |
| SQLAlchemy | Database ORM |
| Alembic | Database migrations |
| WebSockets | Real-time communication |
| JWT | Authentication tokens |
| Redis | Caching and background coordination |

## Database and Storage

| Technology | Purpose |
|---|---|
| PostgreSQL | Primary relational database |
| Redis | Caching and temporary state |
| Object Storage | Profile pictures and documents |
| SQLAlchemy | Database interaction |
| Alembic | Schema migrations |

## Real-Time and Communication

- WebSockets.
- Firebase Cloud Messaging.
- SMS gateway integration.
- Email notification integration.
- Background task processing.

## AI and External Services

- Gemini API or another suitable AI provider.
- Speech recognition services.
- Text-to-speech services.
- Translation services.
- Maps and location APIs.
- Payment gateway integration.

AI and external service providers will be selected based on cost, availability, privacy requirements, and performance.

## Development and Deployment

- Git.
- GitHub.
- Docker.
- Docker Compose.
- Automated testing.
- CI/CD pipelines.
- Cloud hosting.

---

# System Architecture

Kaaryora will initially follow a **Modular Monolith Architecture**.

This allows the application to have independent business modules while keeping deployment and development manageable.

As the platform grows, individual components can be separated into independent services where justified.

## High-Level Architecture

```mermaid
flowchart TB
    subgraph USERS["Platform Users"]
        C[Customers]
        W[Domestic Workers]
        A[Administrators]
        P[Community Partners]
    end

    subgraph FRONTEND["Frontend - React + TypeScript"]
        CF[Customer Interface]
        WF[Worker Interface]
        AF[Admin Interface]
        PF[Partner Interface]
    end

    subgraph BACKEND["Backend - Python + FastAPI"]
        AUTH[Authentication]
        USER[User Management]
        MARKET[Marketplace]
        MATCH[Worker Matching]
        BOOK[FCFS Booking Engine]
        AVAIL[Availability Management]
        CHAT[Messaging]
        NOTIFY[Notifications]
        PAY[Payments]
        AI[AI Services]
        OFFLINE[Offline Synchronization]
        ANALYTICS[Analytics]
    end

    subgraph DATA["Data and Infrastructure"]
        DB[(PostgreSQL)]
        REDIS[(Redis)]
        STORAGE[Object Storage]
        CACHE[Offline Client Storage]
    end

    subgraph EXTERNAL["External Services"]
        GEMINI[AI Provider]
        FCM[Push Notifications]
        SMS[SMS Gateway]
        MAPS[Maps API]
        PAYMENT[Payment Gateway]
    end

    C --> CF
    W --> WF
    A --> AF
    P --> PF

    CF --> AUTH
    WF --> AUTH
    AF --> AUTH
    PF --> AUTH

    FRONTEND --> BACKEND

    BACKEND --> DB
    BACKEND --> REDIS
    BACKEND --> STORAGE

    CF --> CACHE
    WF --> CACHE
    CACHE --> OFFLINE

    AI --> GEMINI
    NOTIFY --> FCM
    NOTIFY --> SMS
    MARKET --> MAPS
    PAY --> PAYMENT
```

## Core Backend Modules

1. Authentication and Authorization.
2. User Management.
3. Customer Management.
4. Worker Management.
5. Service Marketplace.
6. Worker Matching Engine.
7. FCFS Booking Engine.
8. Availability Management.
9. Scheduling Engine.
10. Notification System.
11. Messaging System.
12. Payment Management.
13. AI Integration.
14. Translation Services.
15. Offline Synchronization.
16. Community Management.
17. Worker Career Management.
18. Trust and Safety.
19. Administrative Management.
20. Analytics and Reporting.

Each module will have clearly defined responsibilities, schemas, services, and API routes.

---

# Repository Structure

The proposed repository structure separates frontend, backend, database, testing, and documentation.

```text
kaaryora/
│
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── docker-compose.yml
├── Makefile
│
├── frontend/
│   │
│   ├── public/
│   │   ├── icons/
│   │   ├── images/
│   │   └── manifest.json
│   │
│   ├── src/
│   │   │
│   │   ├── assets/
│   │   │
│   │   ├── components/
│   │   │   ├── common/
│   │   │   ├── customer/
│   │   │   ├── worker/
│   │   │   ├── admin/
│   │   │   └── shared/
│   │   │
│   │   ├── pages/
│   │   │   ├── auth/
│   │   │   ├── customer/
│   │   │   ├── worker/
│   │   │   ├── admin/
│   │   │   └── community/
│   │   │
│   │   ├── layouts/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── context/
│   │   ├── store/
│   │   ├── i18n/
│   │   │   ├── en/
│   │   │   ├── ta/
│   │   │   └── hi/
│   │   │
│   │   ├── offline/
│   │   ├── utils/
│   │   ├── types/
│   │   ├── App.tsx
│   │   └── main.tsx
│   │
│   ├── tests/
│   ├── package.json
│   └── vite.config.ts
│
├── backend/
│   │
│   ├── app/
│   │   │
│   │   ├── api/
│   │   │   └── v1/
│   │   │       ├── auth/
│   │   │       ├── customers/
│   │   │       ├── workers/
│   │   │       ├── services/
│   │   │       ├── bookings/
│   │   │       ├── availability/
│   │   │       ├── notifications/
│   │   │       ├── messages/
│   │   │       ├── payments/
│   │   │       ├── reviews/
│   │   │       ├── community/
│   │   │       ├── admin/
│   │   │       └── analytics/
│   │   │
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   ├── security.py
│   │   │   ├── permissions.py
│   │   │   └── exceptions.py
│   │   │
│   │   ├── database/
│   │   │   ├── connection.py
│   │   │   ├── base.py
│   │   │   └── session.py
│   │   │
│   │   ├── models/
│   │   │   ├── user.py
│   │   │   ├── customer.py
│   │   │   ├── worker.py
│   │   │   ├── service.py
│   │   │   ├── booking.py
│   │   │   ├── availability.py
│   │   │   ├── notification.py
│   │   │   ├── message.py
│   │   │   ├── payment.py
│   │   │   ├── review.py
│   │   │   └── community.py
│   │   │
│   │   ├── schemas/
│   │   ├── repositories/
│   │   │
│   │   ├── services/
│   │   │   ├── auth_service.py
│   │   │   ├── worker_service.py
│   │   │   ├── marketplace_service.py
│   │   │   ├── matching_service.py
│   │   │   ├── booking_service.py
│   │   │   ├── availability_service.py
│   │   │   ├── notification_service.py
│   │   │   ├── messaging_service.py
│   │   │   ├── payment_service.py
│   │   │   └── ai_service.py
│   │   │
│   │   ├── websocket/
│   │   ├── workers/
│   │   ├── integrations/
│   │   ├── middleware/
│   │   └── main.py
│   │
│   ├── tests/
│   │   ├── unit/
│   │   ├── integration/
│   │   └── api/
│   │
│   └── requirements.txt
│
├── database/
│   ├── migrations/
│   ├── seed_data/
│   ├── schema.sql
│   └── er-diagram/
│
├── infrastructure/
│   ├── docker/
│   ├── nginx/
│   └── deployment/
│
├── docs/
│   ├── architecture/
│   │   ├── system-architecture.md
│   │   └── booking-workflow.md
│   │
│   ├── database/
│   │   └── database-design.md
│   │
│   ├── api/
│   │   └── api-documentation.md
│   │
│   ├── product/
│   │   ├── requirements.md
│   │   └── feature-roadmap.md
│   │
│   └── security/
│       └── security-guidelines.md
│
├── scripts/
│   ├── setup.sh
│   └── seed_database.py
│
└── .github/
    ├── workflows/
    ├── ISSUE_TEMPLATE/
    └── PULL_REQUEST_TEMPLATE.md
```

*The directory structure is a planned architecture. Folders and modules will be created progressively as development proceeds.*

---

# Database Architecture

PostgreSQL will be the primary relational database.

The database will maintain users, worker profiles, customer profiles, service categories, bookings, availability, messaging, notifications, and payment records.

## Planned Core Tables

| Table | Responsibility |
|---|---|
| users | Common user authentication and account information |
| customer_profiles | Customer-specific information |
| worker_profiles | Worker professional information |
| admin_profiles | Administrator information |
| community_partners | Community partner information |
| service_categories | Domestic service categories |
| worker_services | Services provided by workers |
| worker_skills | Worker skills and expertise |
| worker_availability | Working hours and available time slots |
| addresses | Customer and worker service locations |
| service_areas | Worker service coverage areas |
| bookings | Booking information |
| booking_status_history | Booking status changes |
| booking_responses | Worker accept/reject responses |
| notifications | Notification records |
| conversations | Customer-worker conversations |
| messages | Conversation messages |
| reviews | Customer and worker feedback |
| payments | Payment records |
| verification_records | Identity and profile verification status |
| complaints | Reported issues and disputes |
| worker_certificates | Training and skill certificates |
| worker_earnings | Worker earnings records |
| community_groups | Local worker communities |
| audit_logs | Important system and administrative activities |

## Important Database Relationships

- One customer can create multiple bookings.
- One worker can receive multiple booking requests.
- One worker can offer multiple services.
- One service category can be associated with many workers.
- One booking can have multiple response records.
- One booking can have multiple status history records.
- One conversation can contain multiple messages.
- One user can receive multiple notifications.
- One worker can have multiple availability slots.
- One community can contain multiple workers.

### Database Design Principles

- Use primary keys and foreign keys.
- Maintain proper relational integrity.
- Use database transactions for booking assignment.
- Prevent overlapping confirmed bookings.
- Store timestamps consistently.
- Maintain audit records for important changes.
- Avoid unnecessary duplication.
- Use indexes for frequently searched fields.
- Store files in object storage rather than directly in database records.

---

# API Architecture

The backend will expose REST APIs through FastAPI.

API endpoints will be organized by module and version.

## Planned Endpoint Groups

### Authentication

```text
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/logout
POST   /api/v1/auth/refresh
GET    /api/v1/auth/me
```

### Customer

```text
GET    /api/v1/customers/profile
PUT    /api/v1/customers/profile
GET    /api/v1/customers/bookings
GET    /api/v1/customers/favourites
```

### Worker

```text
POST   /api/v1/workers/register
GET    /api/v1/workers/profile
PUT    /api/v1/workers/profile
GET    /api/v1/workers/dashboard
PUT    /api/v1/workers/operating-mode
PUT    /api/v1/workers/work-status
GET    /api/v1/workers/earnings
GET    /api/v1/workers/history
```

### Marketplace

```text
GET    /api/v1/services
GET    /api/v1/services/categories
GET    /api/v1/workers/search
GET    /api/v1/workers/{worker_id}
GET    /api/v1/workers/nearby
```

### Booking

```text
POST   /api/v1/bookings
GET    /api/v1/bookings/{booking_id}
GET    /api/v1/bookings
POST   /api/v1/bookings/{booking_id}/accept
POST   /api/v1/bookings/{booking_id}/reject
POST   /api/v1/bookings/{booking_id}/cancel
POST   /api/v1/bookings/{booking_id}/complete
```

### Notifications

```text
GET    /api/v1/notifications
PATCH  /api/v1/notifications/{notification_id}/read
```

### Reviews

```text
POST   /api/v1/reviews
GET    /api/v1/reviews/{worker_id}
```

### Administration

```text
GET    /api/v1/admin/dashboard
GET    /api/v1/admin/users
GET    /api/v1/admin/workers/pending-verification
PUT    /api/v1/admin/workers/{worker_id}/verification
GET    /api/v1/admin/bookings
GET    /api/v1/admin/complaints
```

*These are proposed endpoint contracts. Actual request fields, permissions, responses and error codes will be defined during API implementation.*

---

# Development Roadmap

Kaaryora will be developed incrementally.

The objective is to establish a stable application before introducing advanced modules.

## Phase 1 – Product Planning and Architecture

- [x] Establish project vision.
- [x] Identify primary user roles.
- [x] Define FCFS booking concept.
- [x] Define worker operating modes.
- [x] Identify rural and urban requirements.
- [x] Plan multilingual support.
- [x] Identify major platform modules.
- [x] Propose initial technology stack.
- [x] Design initial repository structure.
- [ ] Complete Software Requirements Specification.
- [ ] Finalize database ER diagram.
- [ ] Finalize API contracts.
- [ ] Finalize detailed UI/UX design.

## Phase 2 – Frontend Foundation

- [ ] Initialize React and TypeScript.
- [ ] Configure Tailwind CSS.
- [ ] Establish design system.
- [ ] Create responsive application layouts.
- [ ] Develop landing page.
- [ ] Develop registration and login pages.
- [ ] Create customer dashboard.
- [ ] Create worker dashboard.
- [ ] Create admin dashboard.
- [ ] Configure application routing.
- [ ] Integrate initial multilingual support.

## Phase 3 – Backend Foundation

- [ ] Initialize FastAPI.
- [ ] Configure PostgreSQL.
- [ ] Configure SQLAlchemy.
- [ ] Configure Alembic migrations.
- [ ] Implement authentication.
- [ ] Implement authorization and role permissions.
- [ ] Create core database models.
- [ ] Establish API structure.
- [ ] Implement error handling.
- [ ] Configure logging.

## Phase 4 – Marketplace Development

- [ ] Customer management.
- [ ] Worker registration.
- [ ] Worker profile management.
- [ ] Service category management.
- [ ] Worker service management.
- [ ] Worker availability.
- [ ] Worker search.
- [ ] Location-based discovery.
- [ ] Booking request creation.
- [ ] FCFS booking allocation.
- [ ] Booking cancellation.
- [ ] Booking history.

## Phase 5 – Real-Time Functionality

- [ ] WebSocket integration.
- [ ] Live booking notifications.
- [ ] Accept/reject operations.
- [ ] Atomic booking assignment.
- [ ] Real-time booking updates.
- [ ] Customer-worker messaging.
- [ ] Push notifications.
- [ ] Appointment reminders.
- [ ] Notification history.

## Phase 6 – Rural and Accessibility Features

- [ ] PWA configuration.
- [ ] Offline caching.
- [ ] IndexedDB integration.
- [ ] Offline synchronization.
- [ ] Low-data mode.
- [ ] Regional language support.
- [ ] Voice-assisted interactions.
- [ ] SMS notification integration.
- [ ] Village-level location discovery.
- [ ] Community-assisted registration.

## Phase 7 – Advanced Intelligence

- [ ] AI worker recommendations.
- [ ] AI booking assistant.
- [ ] Multilingual AI communication.
- [ ] Voice-to-text integration.
- [ ] Text-to-speech integration.
- [ ] Worker career assistant.
- [ ] Demand analytics.
- [ ] Smart scheduling suggestions.
- [ ] Fraud detection assistance.

## Phase 8 – Ecosystem Expansion

- [ ] Digital Work Passport.
- [ ] Worker community system.
- [ ] Worker teams and cooperatives.
- [ ] Household management.
- [ ] Agency management.
- [ ] Apartment association integration.
- [ ] Training and skill development.
- [ ] Regional analytics.

## Phase 9 – Testing and Deployment

- [ ] Unit testing.
- [ ] Integration testing.
- [ ] API testing.
- [ ] Frontend testing.
- [ ] FCFS concurrency testing.
- [ ] Security testing.
- [ ] Offline synchronization testing.
- [ ] Accessibility testing.
- [ ] Performance testing.
- [ ] Docker configuration.
- [ ] Production deployment.
- [ ] Monitoring and logging.

---

# Minimum Viable Product

The first usable release will focus on the fundamental employment and booking workflow.

### MVP Scope

**Customer**

- Registration and login.
- Customer profile.
- Browse service categories.
- Search for workers.
- View worker profiles.
- Create booking requests.
- View booking status.
- Receive booking notifications.
- Review completed services.

**Worker**

- Registration and login.
- Worker profile.
- Service and skill management.
- Online/offline operating mode.
- Available, waitlisted, and booked statuses.
- Receive eligible booking requests.
- Accept or reject requests.
- View bookings.
- Update service completion.
- View basic earnings information.

**Administrator**

- User management.
- Worker verification.
- Service category management.
- Booking monitoring.
- Complaint management.

**Core System**

- PostgreSQL database.
- FastAPI backend.
- React frontend.
- FCFS booking allocation.
- Real-time booking notifications.
- Basic responsive design.
- Initial English and regional language support.

Advanced AI, extensive offline capabilities, and larger community modules will be introduced incrementally.

---

# Future Enhancements

Kaaryora's long-term expansion may include:

| Extension | Vision |
|---|---|
| Kaaryora Academy | Worker education and professional training |
| Kaaryora Voice | Voice and telephone-based access |
| Kaaryora Community | Local employment networks |
| Kaaryora Teams | Worker cooperatives and group services |
| Kaaryora Business | Agency management |
| Kaaryora Enterprise | Apartment associations and residential communities |
| Kaaryora Assist | AI-powered worker and customer assistant |
| Kaaryora Insights | Regional service and employment analytics |

Additional long-term opportunities include permanent employment discovery, long-term household employment arrangements, and expanded regional employment services.

These extensions will be evaluated separately before implementation.

---

# Security and Privacy

Security will be considered throughout development rather than added at the end.

### Application Security

- Password hashing.
- Secure authentication.
- Role-based authorization.
- API request validation.
- Secure file upload handling.
- Rate limiting.
- Protection against common web vulnerabilities.
- Environment-based secrets management.
- Secure communication using HTTPS.
- Database transaction integrity.

### User Privacy

- Collect only required personal information.
- Protect customer and worker contact information.
- Control location information visibility.
- Obtain consent for verification and document processing.
- Avoid exposing exact addresses unnecessarily.
- Provide account and privacy management controls.
- Maintain appropriate administrative audit logs.

### Booking Safety

- Prevent double booking.
- Prevent unauthorized booking acceptance.
- Record booking status transitions.
- Maintain transparent cancellation records.
- Provide reporting and complaint mechanisms.
- Preserve worker control over availability and acceptance.

---

# Contributing

Contributions, suggestions, and feature proposals are welcome.

For contributions:

1. Fork the repository.
2. Create a feature branch.
3. Follow the existing project structure.
4. Implement and test your changes.
5. Submit a pull request with a clear description.

Please report bugs and feature requests through GitHub Issues.

All contributions should respect the project's accessibility, privacy, security, and worker-protection principles.

---

# Project Status

**Current Stage: Planning and Architecture Design**

Kaaryora is currently being planned as a full-stack application.

The repository structure, features, system architecture, technology stack, and development roadmap are proposed foundations. Features should be considered planned until their implementation and testing are completed.

| Component | Status |
|---|---|
| Product vision | Defined |
| Core user roles | Defined |
| FCFS booking concept | Defined |
| Worker availability rules | Defined |
| Rural and urban requirements | Defined |
| Multilingual requirements | Planned |
| Technology stack | Proposed |
| Repository architecture | Proposed |
| Database implementation | Not started |
| Frontend implementation | Not started |
| Backend implementation | Not started |
| AI integrations | Future development |
| Production deployment | Future development |

---

# License

The project's open-source license will be decided before public release.

---

<p align="center">
  <strong>KAARYORA</strong>
  <br />
  Connecting Homes. Empowering Work.
  <br /><br />
  Building an inclusive digital future for domestic workers and households.
</p>
