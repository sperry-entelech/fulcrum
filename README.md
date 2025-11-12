# Fulcrum 🎯

**Designated Driver Management Platform for Greek Life**

> Transforming chaotic phone-based DD coordination into automated, data-driven operations that keep students safe.

---

## The Problem

Every weekend, Greek organizations scramble to coordinate designated drivers through GroupMe messages, overloaded spreadsheets, and phone calls. Coordinators waste hours juggling requests, drivers get overwhelmed with duplicate pickups, riders wait indefinitely without visibility, and nobody tracks accountability. This chaos leads to overworked volunteers, unsafe situations, and stressed leadership teams managing a critical safety operation with consumer tools never designed for the job.

## The Solution

**Fulcrum** is a purpose-built SaaS platform that automates DD operations through intelligent dispatch, real-time GPS tracking, and comprehensive analytics. Organizations set up driver shifts once per semester, riders request rides through a clean interface, drivers accept from an organized queue, and coordinators monitor everything through live dashboards. No more GroupMe spam. No more guesswork. Just reliable, accountable transportation that scales.

---

## ✨ Key Features

- 🚗 **Automated Dispatch** – Smart queue system assigns rides based on driver availability and workload balancing
- 📍 **Live GPS Tracking** – Riders see driver location and ETA in real-time; coordinators monitor all active rides
- 📊 **Analytics Dashboard** – Track driver hours, ride patterns, utilization rates, and operational metrics
- 👥 **Multi-Portal Architecture** – Tailored interfaces for Coordinators, Drivers, Riders, and Admins

---

## 🛠 Tech Stack

### **Next.js 14 with TypeScript**
Modern React framework providing file-based routing, server components for optimal performance, built-in API routes for backend logic, and comprehensive TypeScript support for type safety. The App Router architecture enables clean separation between portals while sharing common components and utilities.

### **Supabase (PostgreSQL + Auth + Realtime)**
Open-source Firebase alternative offering PostgreSQL database with row-level security policies, built-in authentication handling user sessions and role management, and Realtime subscriptions for live location updates and queue changes. The database-driven approach ensures data integrity and enables complex queries for analytics without external services.

### **Tailwind CSS + shadcn/ui**
Utility-first CSS framework for rapid UI development paired with accessible, customizable component library. shadcn/ui provides production-ready components (forms, dialogs, tables) that we own and can modify, avoiding the lock-in of traditional component libraries while maintaining design consistency across all four portals.

### **Google Maps Platform**
Industry-standard mapping solution providing Maps JavaScript API for interactive tracking interfaces, Geocoding API for address validation and coordinate conversion, and Distance Matrix API for accurate ETA calculations with real-time traffic data. Critical for the rider tracking experience and driver navigation.

---

## 🎯 Portal Overview

### **Coordinator Portal**
The command center for DD operations. View the 5x5 shift grid (Monday-Friday × 2 time slots) with drag-and-drop assignment, monitor active rides on a live map, track driver hours to ensure equitable distribution, and analyze operational metrics across the semester. Coordinators set up shifts once and let the system handle the rest.

### **Driver Portal**
Streamlined interface focused on accepting and completing rides. Drivers see an organized queue of pending requests (no more GroupMe chaos), accept rides with one tap, navigate to pickup/dropoff locations with integrated maps, and update status at each stage (Accepted → En Route → Picked Up → Completed). Simple, fast, mobile-optimized.

### **Rider Portal**
Clean request experience where riders enter pickup/dropoff addresses with autocomplete, see estimated wait time based on driver availability, track their assigned driver's location in real-time, and rate their experience after completion. Transparency and safety through visibility.

### **Admin Portal**
Organization-level configuration for chapter leadership. Manage user accounts and role assignments, set driver qualification criteria (license status, car capacity, insurance), configure semester schedules and operational hours, and handle billing/subscription management.

---

## 📁 Project Structure

```
fulcrum/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   └── signup/
│   ├── coordinator/
│   │   ├── dashboard/
│   │   ├── shifts/
│   │   ├── drivers/
│   │   └── analytics/
│   ├── driver/
│   │   ├── dashboard/
│   │   ├── queue/
│   │   └── active/
│   ├── rider/
│   │   ├── request/
│   │   └── track/
│   ├── admin/
│   │   ├── users/
│   │   ├── settings/
│   │   └── billing/
│   └── api/
│       ├── auth/
│       ├── rides/
│       ├── shifts/
│       └── analytics/
├── components/
│   ├── ui/              # shadcn/ui components
│   ├── maps/            # Google Maps wrappers
│   ├── rides/           # Ride cards, status
│   └── shifts/          # Shift grid, assignment
├── lib/
│   ├── supabase/        # Client, queries, types
│   ├── maps/            # Google Maps utilities
│   └── utils/           # Helpers, formatters
├── hooks/               # Custom React hooks
├── types/               # TypeScript definitions
├── docs/                # Documentation
└── public/              # Static assets
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js 18+** and npm/yarn
- **Supabase account** (free tier works for development)
- **Google Maps API key** with Maps JavaScript, Geocoding, and Distance Matrix APIs enabled
- **Git** for version control

### Installation

```bash
# Clone the repository
git clone https://github.com/sperry-entelech/fulcrum.git
cd fulcrum

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# Edit .env.local with your Supabase and Google Maps credentials
```

### Environment Setup

Create `.env.local` with the following variables:

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Google Maps
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_google_maps_api_key

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### Database Setup

1. Create a new Supabase project
2. Run the SQL schema from `docs/ARCHITECTURE.md` in the Supabase SQL editor
3. Enable Row Level Security on all tables
4. Generate TypeScript types: `npm run generate-types`

### Development

```bash
# Start development server
npm run dev

# Open http://localhost:3000
```

---

## 🗺 Roadmap

| Phase | Timeline | Focus | Key Deliverables |
|-------|----------|-------|------------------|
| **MVP** | Weeks 1-4 | Core functionality | Auth, shift management, manual dispatch, basic tracking, simple analytics |
| **Pilot** | Weeks 5-8 | Automation + mobile | Auto-dispatch algorithm, SMS notifications, safety features, mobile-optimized UI |
| **Scale** | Weeks 9-12 | Growth + polish | Billing integration, multi-chapter support, advanced analytics, mobile apps |

**Current Status**: Documentation phase → Ready for development

---

## 📈 Market Opportunity

- **Total Addressable Market (TAM)**: 5,500 Greek chapters in the US × $1,200/semester average = **$50-100M annual**
- **Serviceable Addressable Market (SAM)**: 2,000 chapters with 100+ members (target size) = **$20-40M annual**
- **Serviceable Obtainable Market (SOM)**: 200 chapters in Year 1 (10% of SAM) = **$2-4M annual**

**Revenue Model**: $800-1,500 per semester per chapter based on size (50-100 members = $800, 100-200 = $1,200, 200+ = $1,500)

---

## 📄 License

MIT License - See [LICENSE](LICENSE) for details

## 👤 Author

**Fulcrum Team**
[GitHub](https://github.com/sperry-entelech/fulcrum) · [Documentation](docs/) · [Support](mailto:support@fulcrum.app)

---

**Built with ❤️ for Greek Life safety and operational excellence**
