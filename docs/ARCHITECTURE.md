# Fulcrum Architecture

**Technical Architecture & Design Decisions**

---

## System Overview

### Architecture Principles

1. **Database-First Design** – PostgreSQL as the single source of truth with Row Level Security enforcing access control at the data layer, eliminating complex backend authorization logic

2. **Real-Time by Default** – Supabase Realtime subscriptions for live updates (driver locations, ride queue, status changes) without polling or WebSocket infrastructure

3. **Portal Isolation** – Separate Next.js route groups for each user role with shared components and utilities, enabling independent development and deployment

4. **API-Driven Integration** – Google Maps Platform for geocoding, navigation, and ETA calculations; Supabase REST API for all data operations

5. **Serverless Architecture** – Vercel Edge Functions for API routes, Supabase for database and auth, eliminating server management and enabling automatic scaling

### Tech Stack Rationale

**Next.js 14 with App Router** provides the modern React foundation we need with server components for initial page loads (faster performance), built-in API routes (/api directory) for backend logic without a separate server, file-based routing that maps perfectly to our four-portal structure, and automatic code splitting per route to keep bundle sizes minimal.

**Supabase (PostgreSQL + Auth + Realtime)** replaces what would normally require three separate services. PostgreSQL gives us ACID transactions, complex joins for analytics queries, and materialized views for aggregated data. The built-in auth service handles JWT sessions, password hashing, and email verification without custom code. Realtime subscriptions use database triggers to push changes to connected clients instantly.

**Tailwind CSS + shadcn/ui** strikes the balance between speed and customization. Tailwind's utility classes enable rapid prototyping without context switching to CSS files. shadcn/ui provides production-ready accessible components (dialogs, forms, tables) that we copy into our codebase rather than import from a locked package, giving us full control to modify behavior and styling.

**Google Maps Platform** is the industry standard for mapping and provides three critical APIs: Maps JavaScript API for interactive rider tracking interfaces, Geocoding API to convert "123 Main St" into coordinates and validate addresses, and Distance Matrix API to calculate accurate ETAs using real-time traffic data rather than straight-line distance.

---

## Database Schema

### Complete SQL Schema

```sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- ============================================================================
-- ORGANIZATIONS TABLE
-- ============================================================================
CREATE TABLE organizations (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name VARCHAR(255) NOT NULL,
  university VARCHAR(255) NOT NULL,
  type VARCHAR(50) CHECK (type IN ('fraternity', 'sorority', 'other')) NOT NULL,
  address TEXT,
  city VARCHAR(100),
  state VARCHAR(2),
  zip VARCHAR(10),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_organizations_university ON organizations(university);
CREATE INDEX idx_organizations_type ON organizations(type);

-- ============================================================================
-- SEMESTERS TABLE
-- ============================================================================
CREATE TABLE semesters (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  org_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  name VARCHAR(100) NOT NULL, -- "Fall 2024", "Spring 2025"
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  is_active BOOLEAN DEFAULT false,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

  CONSTRAINT semester_dates_valid CHECK (end_date > start_date),
  CONSTRAINT one_active_semester_per_org UNIQUE (org_id, is_active) WHERE (is_active = true)
);

CREATE INDEX idx_semesters_org ON semesters(org_id);
CREATE INDEX idx_semesters_active ON semesters(is_active) WHERE is_active = true;

-- ============================================================================
-- USERS TABLE
-- ============================================================================
CREATE TABLE users (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  org_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  email VARCHAR(255) NOT NULL UNIQUE,
  name VARCHAR(255) NOT NULL,
  phone VARCHAR(20),
  role VARCHAR(20) CHECK (role IN ('coordinator', 'driver', 'rider', 'admin')) NOT NULL,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_users_org ON users(org_id);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_email ON users(email);

-- ============================================================================
-- DRIVER CRITERIA TABLE
-- ============================================================================
CREATE TABLE driver_criteria (
  user_id UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  license_number VARCHAR(50),
  license_state VARCHAR(2),
  license_expiration DATE,
  car_make VARCHAR(50),
  car_model VARCHAR(50),
  car_year INTEGER,
  car_color VARCHAR(30),
  car_capacity INTEGER CHECK (car_capacity BETWEEN 1 AND 8),
  insurance_provider VARCHAR(100),
  insurance_policy VARCHAR(100),
  insurance_expiration DATE,
  is_approved BOOLEAN DEFAULT false,
  approved_by UUID REFERENCES users(id),
  approved_at TIMESTAMP WITH TIME ZONE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_driver_criteria_approved ON driver_criteria(is_approved);

-- ============================================================================
-- SHIFTS TABLE
-- ============================================================================
CREATE TABLE shifts (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  semester_id UUID NOT NULL REFERENCES semesters(id) ON DELETE CASCADE,
  driver_id UUID REFERENCES users(id) ON DELETE SET NULL,
  day_of_week VARCHAR(10) CHECK (day_of_week IN ('Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday')) NOT NULL,
  time_slot VARCHAR(10) CHECK (time_slot IN ('Early', 'Late')) NOT NULL, -- Early: 8pm-12am, Late: 12am-4am
  shift_date DATE NOT NULL,
  start_time TIME NOT NULL,
  end_time TIME NOT NULL,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

  CONSTRAINT time_slot_valid CHECK (end_time > start_time)
);

CREATE INDEX idx_shifts_semester ON shifts(semester_id);
CREATE INDEX idx_shifts_driver ON shifts(driver_id);
CREATE INDEX idx_shifts_date ON shifts(shift_date);
CREATE INDEX idx_shifts_active ON shifts(is_active) WHERE is_active = true;
CREATE UNIQUE INDEX idx_shifts_unique ON shifts(semester_id, day_of_week, time_slot, shift_date) WHERE is_active = true;

-- ============================================================================
-- RIDES TABLE
-- ============================================================================
CREATE TABLE rides (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  org_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  semester_id UUID NOT NULL REFERENCES semesters(id) ON DELETE CASCADE,
  rider_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  driver_id UUID REFERENCES users(id) ON DELETE SET NULL,

  -- Pickup details
  pickup_address TEXT NOT NULL,
  pickup_lat DECIMAL(10, 8) NOT NULL,
  pickup_lng DECIMAL(11, 8) NOT NULL,

  -- Dropoff details
  dropoff_address TEXT NOT NULL,
  dropoff_lat DECIMAL(10, 8) NOT NULL,
  dropoff_lng DECIMAL(11, 8) NOT NULL,

  -- Status and timing
  status VARCHAR(20) CHECK (status IN ('pending', 'assigned', 'accepted', 'en_route', 'picked_up', 'completed', 'cancelled')) NOT NULL DEFAULT 'pending',
  requested_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  assigned_at TIMESTAMP WITH TIME ZONE,
  accepted_at TIMESTAMP WITH TIME ZONE,
  picked_up_at TIMESTAMP WITH TIME ZONE,
  completed_at TIMESTAMP WITH TIME ZONE,
  cancelled_at TIMESTAMP WITH TIME ZONE,

  -- Additional info
  passenger_count INTEGER DEFAULT 1 CHECK (passenger_count BETWEEN 1 AND 8),
  notes TEXT,
  cancellation_reason TEXT,
  rating INTEGER CHECK (rating BETWEEN 1 AND 5),

  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_rides_org ON rides(org_id);
CREATE INDEX idx_rides_semester ON rides(semester_id);
CREATE INDEX idx_rides_rider ON rides(rider_id);
CREATE INDEX idx_rides_driver ON rides(driver_id);
CREATE INDEX idx_rides_status ON rides(status);
CREATE INDEX idx_rides_requested ON rides(requested_at DESC);

-- ============================================================================
-- DRIVER LOCATIONS TABLE
-- ============================================================================
CREATE TABLE driver_locations (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  driver_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  ride_id UUID REFERENCES rides(id) ON DELETE CASCADE,
  lat DECIMAL(10, 8) NOT NULL,
  lng DECIMAL(11, 8) NOT NULL,
  heading DECIMAL(5, 2), -- 0-360 degrees
  speed DECIMAL(5, 2), -- mph
  accuracy DECIMAL(6, 2), -- meters
  timestamp TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_driver_locations_driver ON driver_locations(driver_id);
CREATE INDEX idx_driver_locations_ride ON driver_locations(ride_id);
CREATE INDEX idx_driver_locations_timestamp ON driver_locations(timestamp DESC);

-- ============================================================================
-- MATERIALIZED VIEW: DRIVER HOURS
-- ============================================================================
CREATE MATERIALIZED VIEW driver_hours AS
SELECT
  s.semester_id,
  s.driver_id,
  u.name AS driver_name,
  COUNT(DISTINCT s.id) AS total_shifts,
  SUM(EXTRACT(EPOCH FROM (s.end_time - s.start_time)) / 3600) AS total_hours,
  COUNT(DISTINCT r.id) AS total_rides,
  AVG(r.rating) AS avg_rating
FROM shifts s
JOIN users u ON u.id = s.driver_id
LEFT JOIN rides r ON r.driver_id = s.driver_id
  AND r.status = 'completed'
  AND r.completed_at >= (s.shift_date + s.start_time)
  AND r.completed_at <= (s.shift_date + s.end_time)
WHERE s.is_active = true
GROUP BY s.semester_id, s.driver_id, u.name;

CREATE UNIQUE INDEX idx_driver_hours_unique ON driver_hours(semester_id, driver_id);

-- Refresh function for materialized view
CREATE OR REPLACE FUNCTION refresh_driver_hours()
RETURNS TRIGGER AS $$
BEGIN
  REFRESH MATERIALIZED VIEW CONCURRENTLY driver_hours;
  RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Triggers to auto-refresh materialized view
CREATE TRIGGER refresh_driver_hours_on_shift_change
AFTER INSERT OR UPDATE OR DELETE ON shifts
FOR EACH STATEMENT EXECUTE FUNCTION refresh_driver_hours();

CREATE TRIGGER refresh_driver_hours_on_ride_change
AFTER INSERT OR UPDATE OR DELETE ON rides
FOR EACH STATEMENT EXECUTE FUNCTION refresh_driver_hours();

-- ============================================================================
-- ROW LEVEL SECURITY POLICIES
-- ============================================================================

-- Enable RLS on all tables
ALTER TABLE organizations ENABLE ROW LEVEL SECURITY;
ALTER TABLE semesters ENABLE ROW LEVEL SECURITY;
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE driver_criteria ENABLE ROW LEVEL SECURITY;
ALTER TABLE shifts ENABLE ROW LEVEL SECURITY;
ALTER TABLE rides ENABLE ROW LEVEL SECURITY;
ALTER TABLE driver_locations ENABLE ROW LEVEL SECURITY;

-- EXAMPLE POLICY 1: Users can only see data from their organization
CREATE POLICY users_own_org ON users
  FOR SELECT
  USING (
    org_id IN (
      SELECT org_id FROM users WHERE id = auth.uid()
    )
  );

-- EXAMPLE POLICY 2: Riders can only see their own rides
CREATE POLICY riders_own_rides ON rides
  FOR SELECT
  USING (
    rider_id = auth.uid()
    OR driver_id = auth.uid()
    OR EXISTS (
      SELECT 1 FROM users
      WHERE id = auth.uid()
      AND org_id = rides.org_id
      AND role IN ('coordinator', 'admin')
    )
  );

-- EXAMPLE POLICY 3: Only coordinators and admins can assign shifts
CREATE POLICY coordinators_manage_shifts ON shifts
  FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM users u
      JOIN semesters s ON s.id = shifts.semester_id
      WHERE u.id = auth.uid()
      AND u.org_id = s.org_id
      AND u.role IN ('coordinator', 'admin')
    )
  );

-- ============================================================================
-- FUNCTIONS
-- ============================================================================

-- Function to get available drivers for a given time
CREATE OR REPLACE FUNCTION get_available_drivers(
  p_org_id UUID,
  p_datetime TIMESTAMP WITH TIME ZONE
) RETURNS TABLE (
  driver_id UUID,
  driver_name VARCHAR,
  current_ride_count INTEGER,
  total_hours DECIMAL
) AS $$
BEGIN
  RETURN QUERY
  SELECT
    u.id AS driver_id,
    u.name AS driver_name,
    COUNT(r.id)::INTEGER AS current_ride_count,
    COALESCE(dh.total_hours, 0) AS total_hours
  FROM users u
  JOIN driver_criteria dc ON dc.user_id = u.id
  LEFT JOIN driver_hours dh ON dh.driver_id = u.id
  LEFT JOIN rides r ON r.driver_id = u.id
    AND r.status IN ('assigned', 'accepted', 'en_route', 'picked_up')
  WHERE u.org_id = p_org_id
    AND u.role = 'driver'
    AND u.is_active = true
    AND dc.is_approved = true
    AND EXISTS (
      SELECT 1 FROM shifts s
      WHERE s.driver_id = u.id
        AND s.shift_date = DATE(p_datetime)
        AND (s.shift_date + s.start_time) <= p_datetime
        AND (s.shift_date + s.end_time) >= p_datetime
    )
  GROUP BY u.id, u.name, dh.total_hours
  ORDER BY current_ride_count ASC, total_hours ASC;
END;
$$ LANGUAGE plpgsql;

-- Function to calculate ride statistics for analytics
CREATE OR REPLACE FUNCTION get_ride_statistics(
  p_semester_id UUID,
  p_start_date DATE,
  p_end_date DATE
) RETURNS TABLE (
  total_rides INTEGER,
  completed_rides INTEGER,
  cancelled_rides INTEGER,
  avg_wait_time_minutes DECIMAL,
  avg_ride_duration_minutes DECIMAL,
  avg_rating DECIMAL
) AS $$
BEGIN
  RETURN QUERY
  SELECT
    COUNT(*)::INTEGER AS total_rides,
    COUNT(*) FILTER (WHERE status = 'completed')::INTEGER AS completed_rides,
    COUNT(*) FILTER (WHERE status = 'cancelled')::INTEGER AS cancelled_rides,
    AVG(EXTRACT(EPOCH FROM (accepted_at - requested_at)) / 60) AS avg_wait_time_minutes,
    AVG(EXTRACT(EPOCH FROM (completed_at - picked_up_at)) / 60) AS avg_ride_duration_minutes,
    AVG(rating) AS avg_rating
  FROM rides
  WHERE semester_id = p_semester_id
    AND requested_at::DATE BETWEEN p_start_date AND p_end_date;
END;
$$ LANGUAGE plpgsql;
```

---

## API Design

### Authentication Endpoints

- `POST /api/auth/signup` – Create new user account with email/password
- `POST /api/auth/login` – Authenticate user and create session
- `POST /api/auth/logout` – Invalidate current session
- `GET /api/auth/session` – Retrieve current user session and profile
- `POST /api/auth/reset-password` – Send password reset email
- `POST /api/auth/update-password` – Update user password

### Ride Management Endpoints

- `GET /api/rides` – List rides (filtered by role: riders see own, drivers see assigned/queue, coordinators see all)
- `POST /api/rides` – Create new ride request with pickup/dropoff coordinates
- `GET /api/rides/:id` – Get single ride details with full history
- `PATCH /api/rides/:id/accept` – Driver accepts assigned ride
- `PATCH /api/rides/:id/pickup` – Driver marks rider as picked up
- `PATCH /api/rides/:id/complete` – Driver completes ride, records final location
- `PATCH /api/rides/:id/cancel` – Cancel ride with reason (rider or coordinator only)
- `POST /api/rides/:id/rate` – Submit post-ride rating (1-5 stars)

### Shift Management Endpoints

- `GET /api/shifts` – List shifts for current semester (5x5 grid data)
- `POST /api/shifts/generate` – Auto-generate shifts for date range (coordinators only)
- `POST /api/shifts` – Create individual shift manually
- `PATCH /api/shifts/:id/assign` – Assign driver to shift (drag-and-drop endpoint)
- `DELETE /api/shifts/:id` – Remove shift or unassign driver
- `GET /api/shifts/driver/:driverId` – Get all shifts for specific driver

### Driver Endpoints

- `GET /api/drivers` – List all approved drivers in organization
- `POST /api/drivers/location` – Update driver's current GPS location
- `GET /api/drivers/:id/location` – Get driver's latest location for tracking
- `POST /api/drivers/criteria` – Submit driver qualification form
- `PATCH /api/drivers/:id/approve` – Approve driver criteria (coordinators only)
- `GET /api/drivers/:id/hours` – Get driver's hours and ride statistics

### Analytics Endpoints

- `GET /api/analytics/hours` – Driver hours leaderboard and distribution
- `GET /api/analytics/rides` – Ride volume over time (daily/weekly breakdowns)
- `GET /api/analytics/usage` – Peak hours heatmap and utilization rates
- `GET /api/analytics/summary` – Dashboard KPIs (total rides, avg wait time, completion rate)

---

## Key Algorithms

### 1. Automatic Dispatch Algorithm

**Purpose**: Assign incoming ride requests to the most appropriate available driver

**Logic Flow**:
1. **Find Available Drivers** – Query all drivers with active shifts covering the current time using `get_available_drivers()` function
2. **Filter by Capacity** – Remove drivers whose current active ride count equals or exceeds their car capacity
3. **Sort by Workload** – Primary sort by current active rides (ascending), secondary sort by total semester hours (ascending) to balance workload
4. **Assign Top Match** – Update ride record with selected driver_id and set status to 'assigned'
5. **Notify Driver** – Trigger Realtime event to driver's queue subscription and send push notification (Phase 2)
6. **Fallback** – If no drivers available, ride remains in 'pending' status and enters coordinator manual assignment queue

**Edge Cases Handled**:
- No available drivers → Ride stays pending, coordinator notified
- Driver doesn't accept within 2 minutes → Auto-reassign to next available driver
- Multiple simultaneous requests → Database transaction ensures one driver per ride

### 2. ETA Calculation

**Purpose**: Provide accurate estimated arrival time to riders tracking their driver

**Logic Flow**:
1. **Fetch Latest Location** – Query most recent entry from `driver_locations` table for assigned driver
2. **Get Destination** – Extract pickup coordinates from ride record
3. **Call Distance Matrix API** – Google Maps Distance Matrix with origin (driver location), destination (pickup location), mode=driving, departure_time=now (uses real-time traffic)
4. **Parse Response** – Extract duration_in_traffic value (in seconds)
5. **Calculate ETA** – Current time + duration = estimated arrival timestamp
6. **Cache Result** – Store in Redis with 30-second TTL to avoid repeated API calls
7. **Update Every 10 Seconds** – Rider's tracking interface polls this endpoint, recalculates as driver location updates

**Accuracy Factors**:
- Real-time traffic conditions from Google
- Driver's actual GPS location updates every 10 seconds
- Fallback to straight-line distance × average speed if API fails

### 3. Shift Generation

**Purpose**: Automatically create the semester's shift grid (Monday-Friday, 2 slots per day)

**Logic Flow**:
1. **Input Parameters** – Semester start_date, end_date from database record
2. **Initialize Loop** – Current date = start_date
3. **Iterate Through Days**:
   - If current day is Monday-Friday (skip weekends)
   - Create two shift records: Early (8pm-12am) and Late (12am-4am)
   - Set driver_id = NULL (unassigned), is_active = true
   - Increment current date by 1
4. **Boundary Check** – Stop when current date > end_date
5. **Skip Breaks** – Optional: Skip university break periods (Thanksgiving, Spring Break) by checking against holiday calendar
6. **Bulk Insert** – Insert all generated shifts in single transaction for performance

**Configuration**:
- Time slots configurable per organization (some may run 9pm-1am, 1am-5am)
- Option to include weekends for high-volume chapters
- Automatic skip of university-defined holiday periods

---

## Real-Time Architecture

### Supabase Realtime Subscriptions

**Driver Location Updates** (Every 10 seconds while on active ride)
```typescript
// Driver's app sends location
supabase.from('driver_locations').insert({
  driver_id: currentUser.id,
  ride_id: activeRide.id,
  lat: position.coords.latitude,
  lng: position.coords.longitude,
  heading: position.coords.heading,
  timestamp: new Date()
})

// Rider's app listens for updates
supabase
  .from('driver_locations')
  .on('INSERT', payload => {
    if (payload.new.ride_id === currentRide.id) {
      updateMapMarker(payload.new.lat, payload.new.lng)
      recalculateETA()
    }
  })
  .subscribe()
```

**Ride Queue Updates** (Driver sees new requests instantly)
```typescript
// Driver dashboard subscribes to pending rides
supabase
  .from('rides')
  .on('INSERT', payload => {
    if (payload.new.status === 'pending' && isOnShift()) {
      addToQueue(payload.new)
      playNotificationSound()
    }
  })
  .on('UPDATE', payload => {
    if (payload.new.status === 'assigned' && payload.new.driver_id === currentUser.id) {
      moveToAcceptedList(payload.new)
    }
  })
  .subscribe()
```

**Coordinator Dashboard** (Live monitoring of all active rides)
```typescript
// Subscribe to all rides for organization
supabase
  .from('rides')
  .on('*', payload => {
    if (payload.eventType === 'UPDATE') {
      updateRideStatus(payload.new.id, payload.new.status)
      refreshAnalytics()
    }
  })
  .subscribe()
```

### Performance Considerations

- **Connection Pooling** – Each client maintains single WebSocket connection, all subscriptions share it
- **Selective Filtering** – RLS policies ensure users only receive updates for data they can access
- **Batching** – Location updates batched every 10 seconds instead of continuous streaming
- **Cleanup** – Unsubscribe from channels when user navigates away to free server resources

---

## Security Architecture

### Row Level Security Example

This policy ensures riders can only see their own rides, drivers see assigned rides, and coordinators see all rides in their organization:

```sql
CREATE POLICY rides_access_control ON rides
  FOR SELECT
  USING (
    -- Rider sees own rides
    rider_id = auth.uid()

    -- Driver sees assigned rides
    OR driver_id = auth.uid()

    -- Coordinator/Admin sees all org rides
    OR EXISTS (
      SELECT 1 FROM users
      WHERE id = auth.uid()
      AND org_id = rides.org_id
      AND role IN ('coordinator', 'admin')
    )
  );
```

### Additional Security Measures

- **JWT Authentication** – Supabase Auth issues short-lived JWTs (1 hour expiry), refresh tokens for session persistence
- **API Rate Limiting** – Vercel Edge Middleware limits ride creation to 10 requests/minute per user to prevent spam
- **Input Validation** – Zod schemas validate all API inputs before database operations
- **SQL Injection Prevention** – Parameterized queries via Supabase client, never string concatenation
- **XSS Protection** – React's automatic escaping + Content Security Policy headers
- **CORS Configuration** – Strict origin whitelist (only production and localhost domains)
- **Secrets Management** – Environment variables for API keys, never committed to Git

---

## Deployment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         VERCEL                               │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Next.js App │  │  API Routes  │  │ Edge Functions│      │
│  │  (Static)    │  │ (Serverless) │  │  (Middleware) │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│         │                  │                  │              │
└─────────┼──────────────────┼──────────────────┼──────────────┘
          │                  │                  │
          ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────────┐
│                       SUPABASE                               │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  PostgreSQL  │  │     Auth     │  │   Realtime   │      │
│  │   Database   │  │   Service    │  │  WebSockets  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
          │
          │
          ▼
┌─────────────────────────────────────────────────────────────┐
│                  GOOGLE MAPS PLATFORM                        │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Maps JS    │  │  Geocoding   │  │Distance Matrix│      │
│  │     API      │  │     API      │  │     API      │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

### Infrastructure Costs

**Low Volume** (50 chapters, ~2,000 rides/month)
- Vercel: Free tier (500GB bandwidth, 100GB build time)
- Supabase: $25/month (Pro plan, 8GB database, 500GB bandwidth)
- Google Maps: ~$40/month (Maps loads + geocoding + distance matrix)
- **Total: ~$10/month** (after Google Maps $200 monthly credit)

**Medium Volume** (500 chapters, ~20,000 rides/month)
- Vercel: $20/month (Pro plan, 1TB bandwidth)
- Supabase: $100/month (Team plan, 50GB database, 2TB bandwidth)
- Google Maps: ~$250/month (higher API usage)
- **Total: ~$175/month** (after credits, scales with usage)

**Auto-Scaling**: Both Vercel and Supabase scale automatically with traffic, no manual provisioning

---

## Development Workflow

### Local Development
```bash
npm run dev              # Start Next.js dev server on :3000
npm run db:types         # Generate TypeScript types from Supabase schema
npm run lint             # ESLint + TypeScript checks
npm run test             # Jest unit tests
```

### Database Migrations
```bash
# Using Supabase CLI
supabase migration new add_ride_notes_column
# Edit migration file in supabase/migrations/
supabase db push         # Apply to remote database
```

### Deployment Pipeline
1. Push to GitHub (main branch)
2. Vercel auto-deploys (build + deploy in ~2 minutes)
3. Environment variables loaded from Vercel dashboard
4. Database migrations run via Supabase dashboard SQL editor
5. Production URL: https://fulcrum.vercel.app

---

**Architecture Version**: 1.0
**Last Updated**: 2025-11-12
