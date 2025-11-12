# Fulcrum Quickstart Build Guide

**Build the Complete Platform in 18 Prompts**

---

## Introduction

This guide contains exact prompts to build Fulcrum from scratch using AI coding assistants like **Cursor** or **Claude Code**. Each prompt is designed to be copy-pasted directly into your AI assistant for autonomous implementation.

### What You'll Build

- ✅ Full-stack Next.js 14 application with TypeScript
- ✅ Supabase PostgreSQL database with Row Level Security
- ✅ Four role-based portals (Coordinator, Driver, Rider, Admin)
- ✅ Google Maps integration for tracking and geocoding
- ✅ Real-time updates with Supabase Realtime
- ✅ Complete authentication and authorization system
- ✅ Production-ready deployment on Vercel

### Prerequisites

- **Node.js 18+** installed
- **Git** for version control
- **Supabase account** (free tier works)
- **Google Cloud account** with billing enabled (for Maps API)
- **Code editor** (VS Code recommended)
- **AI Coding Assistant** (Cursor or Claude Code)

### Estimated Time

**Total**: ~16 hours spread across 8 phases
- Setup: 1 hour
- Database: 2 hours
- Auth: 2 hours
- Coordinator Portal: 3 hours
- Driver Portal: 2.5 hours
- Rider Portal: 2 hours
- Analytics: 1.5 hours
- Polish & Deploy: 2 hours

---

## Phase 1: Project Setup

### Prompt 1: Initialize Next.js Project with Dependencies

```
Create a new Next.js 14 project called "fulcrum" with the following specifications:

SETUP:
- Use Next.js 14 with App Router (app directory)
- TypeScript for type safety
- Tailwind CSS for styling
- ESLint and Prettier for code quality

DEPENDENCIES TO INSTALL:
- @supabase/supabase-js (^2.38.0) - Database and auth client
- @supabase/auth-helpers-nextjs - Next.js auth integration
- @googlemaps/js-api-loader - Google Maps integration
- react-hook-form - Form handling
- zod - Schema validation
- date-fns - Date formatting
- lucide-react - Icon library

DEV DEPENDENCIES:
- @types/google.maps - TypeScript types for Google Maps

PROJECT STRUCTURE:
Create the following directory structure:
/app
  /(auth)
    /login
    /signup
  /coordinator
    /dashboard
    /shifts
    /drivers
    /analytics
  /driver
    /dashboard
    /queue
    /active
  /rider
    /request
    /track
  /admin
    /users
    /settings
  /api
    /auth
    /rides
    /shifts
    /analytics
/components
  /ui
  /maps
  /rides
  /shifts
/lib
  /supabase
  /maps
  /utils
/hooks
/types
/public

CONFIGURATION:
- Set up TypeScript with strict mode
- Configure Tailwind with custom theme (navy blue #1e3a8a primary, gold #f59e0b accent)
- Add .env.example with placeholder variables:
  - NEXT_PUBLIC_SUPABASE_URL
  - NEXT_PUBLIC_SUPABASE_ANON_KEY
  - NEXT_PUBLIC_GOOGLE_MAPS_API_KEY
  - NEXT_PUBLIC_APP_URL

Create a clean README.md with installation instructions.

Initialize git repository and create initial commit.
```

---

### Prompt 2: Configure Supabase Client

```
Set up Supabase client configuration for the Fulcrum application.

CREATE FILE: lib/supabase/client.ts
- Create a singleton Supabase client using createClientComponentClient
- Export typed client for use in client components
- Add proper TypeScript types for Database schema (we'll generate these later)

CREATE FILE: lib/supabase/server.ts
- Create server-side Supabase client using cookies() from next/headers
- Export functions: createServerClient, createServerActionClient
- Use for Server Components and Server Actions

CREATE FILE: lib/supabase/middleware.ts
- Create middleware client for auth session refresh
- Export updateSession function to be used in middleware.ts

CREATE FILE: middleware.ts (root)
- Implement Next.js middleware that:
  - Refreshes Supabase auth session on every request
  - Protects authenticated routes (/coordinator, /driver, /rider, /admin)
  - Redirects unauthenticated users to /login
  - Redirects authenticated users away from /login to their role-specific dashboard

ENVIRONMENT VARIABLES:
- Read from NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY
- Add error handling for missing environment variables

Add comments explaining the purpose of each client type (client components vs. server components vs. middleware).
```

---

### Prompt 3: Install and Configure shadcn/ui

```
Set up shadcn/ui component library for the Fulcrum application.

INITIALIZATION:
Run: npx shadcn-ui@latest init
Configure with:
- Style: Default
- Base color: Slate
- CSS variables: Yes
- Tailwind config: Yes

INSTALL CORE COMPONENTS:
Run these commands to install essential components:
- npx shadcn-ui@latest add button
- npx shadcn-ui@latest add input
- npx shadcn-ui@latest add label
- npx shadcn-ui@latest add card
- npx shadcn-ui@latest add form
- npx shadcn-ui@latest add select
- npx shadcn-ui@latest add dialog
- npx shadcn-ui@latest add table
- npx shadcn-ui@latest add badge
- npx shadcn-ui@latest add avatar
- npx shadcn-ui@latest add tabs
- npx shadcn-ui@latest add toast
- npx shadcn-ui@latest add dropdown-menu

CUSTOMIZATION:
Update the Tailwind theme in tailwind.config.ts to include Fulcrum brand colors:
- Primary: navy blue (#1e3a8a)
- Accent: gold (#f59e0b)
- Status colors: pending (gray), assigned (blue), en_route (purple), picked_up (amber), completed (green), cancelled (red)

Create a global CSS file (app/globals.css) with:
- CSS variables for theme colors
- Base styles for headings and body text
- Custom utility classes for common patterns

Update components.json with Fulcrum-specific configuration.

Test that components are working by creating a simple test page.
```

---

## Phase 2: Database Schema

### Prompt 4: Create Supabase Database Schema

```
Create the complete Fulcrum database schema in Supabase.

INSTRUCTIONS:
Use the SQL schema provided in docs/ARCHITECTURE.md (the complete schema with all tables, indexes, RLS policies, functions, and materialized views).

TABLES TO CREATE (in order):
1. organizations - Greek organizations (fraternities/sororities)
2. semesters - Semester periods with start/end dates
3. users - User accounts with role-based access
4. driver_criteria - Driver qualification information
5. shifts - Driver shift assignments (5x5 grid data)
6. rides - Ride requests and tracking
7. driver_locations - GPS location history for tracking

ADDITIONAL DATABASE OBJECTS:
- Materialized view: driver_hours (aggregated driver statistics)
- Functions: get_available_drivers(), get_ride_statistics()
- Refresh triggers for materialized view
- Row Level Security policies for all tables
- Indexes for query optimization

IMPLEMENTATION STEPS:
1. Go to your Supabase project dashboard
2. Navigate to SQL Editor
3. Create a new query
4. Copy the complete schema from docs/ARCHITECTURE.md
5. Execute the SQL script
6. Verify all tables were created successfully
7. Test RLS policies are enabled

VERIFICATION:
After running the schema:
- Check that all 7 tables appear in Table Editor
- Verify RLS is enabled (shield icon appears on tables)
- Test that the materialized view exists
- Confirm functions are listed in Database > Functions

SEED DATA (Optional):
Create a seed data script that inserts:
- 1 test organization (Beta Tau Chapter at University of Georgia)
- 1 active semester (Spring 2025)
- 5 test users (1 coordinator, 2 drivers, 1 rider, 1 admin) with proper roles
- 2 approved driver criteria records
- 5 test shifts for the current week

Save any seed SQL scripts to /supabase/seed.sql for future use.
```

---

### Prompt 5: Generate TypeScript Types from Database

```
Generate TypeScript types from the Supabase database schema.

METHOD 1 - Using Supabase CLI (Recommended):
If you have Supabase CLI installed:
1. Run: npx supabase login
2. Run: npx supabase link --project-ref YOUR_PROJECT_REF
3. Run: npx supabase gen types typescript --linked > lib/supabase/database.types.ts

This generates types directly from your live database schema.

METHOD 2 - Manual Type Definitions:
If CLI is not available, create lib/supabase/database.types.ts manually with interfaces for:

- Database (root type with public schema)
- Tables (all table types)
- Enums (role, status, day_of_week, time_slot)

EXAMPLE STRUCTURE:
```typescript
export type Json = string | number | boolean | null | { [key: string]: Json | undefined } | Json[]

export interface Database {
  public: {
    Tables: {
      organizations: {
        Row: { /* fields */ }
        Insert: { /* fields */ }
        Update: { /* fields */ }
      }
      // ... all other tables
    }
    Enums: {
      user_role: 'coordinator' | 'driver' | 'rider' | 'admin'
      ride_status: 'pending' | 'assigned' | 'accepted' | 'en_route' | 'picked_up' | 'completed' | 'cancelled'
      // ... other enums
    }
  }
}
```

UPDATE CLIENT:
Modify lib/supabase/client.ts to use typed database:
```typescript
export const supabase = createClientComponentClient<Database>()
```

CREATE HELPER TYPES:
In types/index.ts, create convenience types:
```typescript
export type Organization = Database['public']['Tables']['organizations']['Row']
export type User = Database['public']['Tables']['users']['Row']
export type Ride = Database['public']['Tables']['rides']['Row']
export type Shift = Database['public']['Tables']['shifts']['Row']
// ... etc
```

VERIFICATION:
Test that types work by importing and using them in a component with proper autocomplete.
```

---

## Phase 3: Authentication

### Prompt 6: Build Login and Signup Pages

```
Create authentication pages (login and signup) for the Fulcrum application.

CREATE FILE: app/(auth)/login/page.tsx

Build a login page with:
- Email and password input fields using shadcn/ui Form components
- React Hook Form for form handling
- Zod schema validation (email must be valid, password min 6 chars)
- Submit handler that calls Supabase auth.signInWithPassword()
- Error handling with toast notifications
- "Forgot password?" link (placeholder for now)
- "Don't have an account? Sign up" link to signup page
- Loading state during authentication
- Redirect to role-specific dashboard after successful login (read from users table)

STYLING:
- Centered card layout on navy blue gradient background
- Fulcrum logo/title at top
- Clean, professional form design
- Responsive (works on mobile)

CREATE FILE: app/(auth)/signup/page.tsx

Build a signup page with:
- Multi-step form:
  Step 1: Email, password, confirm password
  Step 2: Name, phone number
  Step 3: Role selection (Coordinator, Driver, Rider, Admin)
  Step 4: Organization selection (join existing or create new)

- Form validation:
  - Email must be valid and unique
  - Password min 8 chars with at least 1 number
  - Passwords must match
  - Phone number format validation
  - All fields required

- Submit flow:
  1. Create Supabase auth user with auth.signUp()
  2. Insert user record in users table with org_id and role
  3. If creating new org, insert into organizations table first
  4. Send email verification (Supabase handles this)
  5. Show success message: "Account created! Check your email to verify."

- "Already have an account? Login" link

CREATE FILE: app/(auth)/layout.tsx
- Shared layout for auth pages
- Clean background design
- No navigation (public pages)

ERROR HANDLING:
- Display user-friendly error messages
- Handle duplicate email gracefully
- Network error handling

After completion, test the full signup → email verification → login flow.
```

---

### Prompt 7: Create Auth Context and Protected Routes

```
Set up authentication context and role-based route protection.

CREATE FILE: lib/auth/context.tsx

Build an AuthContext that provides:
- currentUser state (includes user profile from users table)
- session state from Supabase
- loading state
- Functions: signIn(), signUp(), signOut(), resetPassword()
- Automatic session refresh

Implementation:
- Use React Context API
- Subscribe to Supabase auth.onAuthStateChange()
- Fetch user profile from users table after session established
- Include organization data (join query)
- Cache user data to minimize database calls

Export AuthProvider component and useAuth() hook.

CREATE FILE: components/auth/ProtectedRoute.tsx

Build a route protection component that:
- Checks if user is authenticated
- Verifies user has required role for the route
- Redirects to /login if not authenticated
- Shows "Access Denied" if wrong role
- Displays loading state while checking auth

Example usage:
```tsx
<ProtectedRoute allowedRoles={['coordinator', 'admin']}>
  <CoordinatorDashboard />
</ProtectedRoute>
```

UPDATE: app/layout.tsx
- Wrap entire app in AuthProvider
- Keep layout minimal (just providers)

UPDATE: middleware.ts
Enhance middleware to:
- Check user role from database
- Redirect coordinators to /coordinator
- Redirect drivers to /driver
- Redirect riders to /rider
- Redirect admins to /admin
- Prevent cross-role access (coordinator can't access /driver routes)

CREATE FILE: app/api/auth/callback/route.ts
- Handle OAuth callback (if implementing Google/social login in future)
- For now, create placeholder

TESTING:
1. Test signup flow creates proper user record
2. Test login redirects to correct portal based on role
3. Test accessing wrong portal redirects appropriately
4. Test logout clears session
```

---

## Phase 4: Coordinator Portal

### Prompt 8: Build Coordinator Dashboard

```
Create the Coordinator dashboard with live operations monitoring.

CREATE FILE: app/coordinator/dashboard/page.tsx

Build a dashboard with four sections:

SECTION 1: KPI Cards (Top of page)
Display 4 metric cards:
- Active Rides Now (real-time count of rides with status: assigned, en_route, picked_up)
- Drivers On Shift (count of drivers with active shift covering current time)
- Pending Requests (rides in 'pending' status awaiting assignment)
- Rides Today (count of all rides requested today)

Use shadcn/ui Card components with large numbers and trend indicators.

SECTION 2: Live Operations Map
- Google Maps component showing:
  - All active rides plotted with custom markers
  - Driver locations (car icons) for drivers currently on rides
  - Pickup locations (blue pins)
  - Dropoff locations (green pins)
- Real-time updates (subscribe to driver_locations and rides tables)
- Clickable markers that show ride details in popup
- Map bounds auto-adjust to fit all markers

SECTION 3: Active Rides List
Table with columns:
- Rider Name
- Driver Name (or "Unassigned" if pending)
- Status (with color-coded badge)
- Requested At (relative time: "5 minutes ago")
- ETA (for assigned rides)
- Actions (View Details, Manual Assign if pending)

Sortable by any column.
Real-time updates via Supabase Realtime subscription.

SECTION 4: Quick Actions
Buttons for common tasks:
- [View Shift Grid] → Navigate to /coordinator/shifts
- [Manage Drivers] → Navigate to /coordinator/drivers
- [View Analytics] → Navigate to /coordinator/analytics
- [Manual Dispatch] → Opens dialog to create ride and assign driver

DATA FETCHING:
- Use Server Components for initial data load
- Client Components for real-time subscriptions
- Implement Supabase Realtime subscriptions for:
  - rides table (any change)
  - driver_locations table (new locations)
  - shifts table (if assignments change)

LAYOUT:
- Responsive grid layout (2 columns on desktop, 1 on mobile)
- Professional, clean design
- Navy blue header with Fulcrum logo
- Navigation sidebar (Dashboard, Shifts, Drivers, Analytics)

ERROR HANDLING:
- Loading skeletons for initial data
- Error boundaries for failed subscriptions
- Graceful fallback if Google Maps fails to load
```

---

### Prompt 9: Build Shift Management Grid

```
Create the interactive shift management grid for assigning drivers to shifts.

CREATE FILE: app/coordinator/shifts/page.tsx

Build a shift grid interface with:

HEADER SECTION:
- Semester selector dropdown (show all semesters, indicate active one)
- Date range display (semester start - end)
- [Generate Shifts] button (creates blank shifts for semester)
- Week navigation: [← Previous Week] [Next Week →]

SHIFT GRID (5x5 Table):
```
        Monday    Tuesday   Wednesday Thursday  Friday
Early   [Driver]  [Driver]  [Empty]   [Driver]  [Empty]
Late    [Empty]   [Driver]  [Driver]  [Driver]  [Driver]
```

Table structure:
- Rows: Time slots (Early: 8pm-12am, Late: 12am-4am)
- Columns: Days of week (Monday-Friday)
- Cells: Shift slots showing assigned driver name or "Empty"

DRIVER SIDEBAR:
List of approved drivers with:
- Name
- Total hours this semester
- Drag handle icon
- Filter: Show only approved drivers

DRAG-AND-DROP FUNCTIONALITY:
Implement drag-and-drop using @dnd-kit/core or similar:
1. Drag driver from sidebar
2. Drop onto shift slot in grid
3. Call API to assign driver to shift
4. Update UI optimistically
5. Show success toast

VALIDATION:
Prevent:
- Assigning same driver to overlapping shifts (same time slot, same date)
- Assigning unapproved drivers
- Assigning to shifts outside semester date range

SHIFT GENERATION LOGIC:
When [Generate Shifts] clicked:
1. Prompt: "Generate shifts for [Semester Name]? This will create shifts for all weekdays."
2. Call API endpoint: POST /api/shifts/generate
3. Backend creates shift records:
   - Loop through all dates from semester start to end
   - Skip weekends (Sat/Sun)
   - Create 2 shifts per weekday (Early and Late)
   - Set driver_id = NULL (unassigned)
4. Refresh grid to show newly created shifts

EMPTY SLOT BEHAVIOR:
- Show "Assign Driver" button on hover
- Click opens dropdown to select driver
- Alternative to drag-and-drop

BULK OPERATIONS:
- [Clear All Assignments] button (confirmation dialog)
- [Copy Previous Week] button (duplicates previous week's assignments)

DATA FETCHING:
- Fetch shifts for selected week
- Subscribe to shifts table for real-time updates if other coordinators make changes

STYLING:
- Grid with borders and hover states
- Color-coded by driver (each driver gets consistent color)
- Show hours next to driver name in cell
- Mobile: Collapse to list view instead of grid
```

---

### Prompt 10: Build Driver Management Interface

```
Create the driver management interface for approving and monitoring drivers.

CREATE FILE: app/coordinator/drivers/page.tsx

Build a driver management interface with two tabs:

TAB 1: All Drivers

DRIVERS TABLE:
Columns:
- Name
- Email
- Phone
- Car Info (Make, Model, Year, Color)
- Capacity
- Status (Approved / Pending / Rejected)
- Hours This Semester
- Avg Rating
- Actions (View, Edit, Approve/Reject)

Features:
- Search by name or email
- Filter by status (All, Approved, Pending, Rejected)
- Sort by any column
- Pagination (25 per page)
- Export to CSV button

ROW ACTIONS:
- [View Details] → Opens dialog with full driver info
- [Approve] → Updates driver_criteria.is_approved = true
- [Reject] → Shows reason dialog, updates status
- [Edit] → Opens edit form for driver criteria

TAB 2: Pending Approvals

Shows drivers awaiting approval with detailed criteria forms:

For each pending driver, display card with:
- Driver photo (if uploaded, otherwise avatar with initials)
- Name, email, phone
- License information:
  - License number (last 4 digits visible: XXX-XXX-1234)
  - State
  - Expiration date (highlight if expired)
- Car information:
  - Make, Model, Year
  - Color
  - Capacity (1-8 passengers)
- Insurance information:
  - Provider
  - Policy number (masked)
  - Expiration date (highlight if expired)

- [Approve] button (green)
- [Request More Info] button (yellow) - sends email to driver
- [Reject] button (red) - requires reason

APPROVAL FLOW:
1. Coordinator clicks [Approve]
2. Confirmation dialog: "Approve [Name] as driver?"
3. Updates driver_criteria.is_approved = true
4. Sets approved_by = coordinator user_id
5. Sets approved_at = current timestamp
6. Sends email notification to driver
7. Removes from pending list

VALIDATION:
Before allowing approval, check:
- License not expired
- Insurance not expired
- Car capacity is valid number
- All required fields filled

BULK ACTIONS:
- Select multiple drivers (checkboxes)
- [Approve Selected] button
- [Export Selected] for record-keeping

CREATE FILE: app/coordinator/drivers/[id]/page.tsx

Individual driver detail page showing:
- Full driver profile
- Shift history (calendar view of all assigned shifts)
- Ride history (table of completed rides)
- Performance metrics:
  - Total hours
  - Total rides
  - Average rating
  - Acceptance rate
  - Average wait time
  - Completion rate
- Chart: Hours per week over semester
- Recent ratings and feedback from riders

ACTIONS:
- [Edit Driver Info] → Form to update criteria
- [Deactivate Driver] → Sets is_active = false
- [View Shifts] → Navigate to shifts page filtered for this driver
- [Download Report] → PDF of driver performance

DATA FETCHING:
- Fetch drivers from users table (role = 'driver')
- Join with driver_criteria table
- Join with driver_hours materialized view for stats
- Subscribe to driver_criteria for real-time approval updates

STYLING:
- Professional table design
- Status badges with colors (Approved: green, Pending: yellow, Rejected: red)
- Hover effects on rows
- Responsive (cards on mobile instead of table)
```

---

## Phase 5: Driver Portal

### Prompt 11: Build Driver Dashboard

```
Create the Driver dashboard optimized for mobile use during shifts.

CREATE FILE: app/driver/dashboard/page.tsx

Build a mobile-first dashboard with three sections:

SECTION 1: Shift Status Banner (Top)
If driver is currently on shift:
- Large banner: "🚗 You're On Shift!"
- Shift time: "Early Shift (8:00pm - 12:00am)"
- Time remaining: "3 hours 28 minutes remaining"
- Background: Navy blue gradient

If driver is NOT on shift:
- Banner: "You're off shift"
- Next shift: "Next shift: Tomorrow at 8:00pm"
- Background: Gray

SECTION 2: Quick Stats Cards
Three cards side-by-side:
- Hours Today: "2.5 hours"
- Hours This Semester: "8.0 hours"
- Rides Completed Today: "7 rides"

Include small trend indicators (up/down from previous period).

SECTION 3: Navigation Tiles
Large, tappable tiles for main actions:
- [Ride Queue] → /driver/queue (show badge with pending count)
- [Active Ride] → /driver/active (badge if ride active)
- [My Shifts] → View calendar of assigned shifts
- [My Stats] → Detailed performance metrics
- [Settings] → Profile, notifications, preferences

ACTIVE RIDE ALERT:
If driver has an active ride (status: assigned, accepted, en_route, picked_up):
- Show prominent alert at top: "🚨 You have an active ride!"
- [Go to Active Ride] button (large, gold background)
- Auto-redirect to /driver/active if ride in en_route or picked_up status

RECENT ACTIVITY:
Timeline showing recent actions:
- "Completed ride for Sarah K. - 15 minutes ago"
- "Started shift - 2 hours ago"
- "Accepted ride for Mike R. - 3 hours ago"

DATA FETCHING:
- Check if driver is currently on shift (query shifts table for current time)
- Fetch driver's hours from driver_hours materialized view
- Check for active rides (rides table where driver_id = current user and status not completed/cancelled)
- Fetch recent ride history for timeline

REAL-TIME UPDATES:
- Subscribe to rides table for new assignments
- Show toast notification when new ride assigned: "🚗 New ride assigned!"
- Play sound notification (optional, Phase 2)

LAYOUT:
- Mobile-optimized (designed for phone while driving)
- Large touch targets (min 44px tap area)
- High contrast text
- Dark mode option (Phase 2)

SAFETY MESSAGE:
- Footer: "⚠️ Always pull over safely before using this app while driving"

ERROR HANDLING:
- Handle no shifts assigned: Show message "No shifts scheduled. Contact your coordinator."
- Handle GPS permission denied: Show banner "Enable location services to accept rides"
```

---

### Prompt 12: Build Ride Queue Interface

```
Create the driver's ride queue showing pending and assigned rides.

CREATE FILE: app/driver/queue/page.tsx

Build a queue interface with two tabs:

TAB 1: Available Rides (Assigned to Me)

Show list of rides with status 'assigned' where driver_id = current user.

Each ride card displays:
- Rider name (first name + last initial: "Emily R.")
- Requested time (relative: "2 minutes ago")
- Pickup address (street + city: "123 Main St, Athens")
- Dropoff address
- Passenger count (with icon: 👥 2 passengers)
- Distance to pickup (calculated from driver's current location: "0.8 mi away")
- Notes (if provided by rider: "I'll be wearing a red jacket")

Large [ACCEPT RIDE] button (green, full-width)

Ride cards sorted by:
1. Oldest first (FIFO)
2. Closest to driver's location

ACCEPT RIDE FLOW:
1. Tap [ACCEPT RIDE]
2. Show confirmation dialog:
   "Accept ride for Emily R.?"
   - Pickup: 123 Main St
   - Dropoff: 456 Oak Ave
   - Passengers: 1
   [Cancel] [Confirm]
3. On Confirm:
   - Update ride status to 'accepted'
   - Record accepted_at timestamp
   - Remove from queue
   - Navigate to /driver/active

EMPTY STATE:
If no assigned rides:
- Show message: "No pending rides"
- Icon: Empty queue illustration
- "New rides will appear here automatically"

TAB 2: All Pending Rides (Phase 2 - Manual Queue)

Shows all rides with status 'pending' (not yet assigned to any driver).
Driver can manually claim rides (used if auto-dispatch is off).

Each ride shows same info as Tab 1.
Button: [CLAIM RIDE] instead of [ACCEPT RIDE]

DATA FETCHING:
- Fetch rides where driver_id = current user AND status = 'assigned'
- Query driver's current location (latest from driver_locations or use HTML5 geolocation)
- Calculate distance to each pickup using Haversine formula or Google Distance Matrix

REAL-TIME UPDATES:
- Subscribe to rides table:
  - INSERT event: New ride appears in queue
  - UPDATE event: Ride status changes (remove if no longer assigned)
  - DELETE event: Ride cancelled (remove from queue)

- Show toast notification on new ride: "🚗 New ride assigned!"

AUTO-REFRESH:
- Poll rides table every 10 seconds as backup to Realtime
- Refresh on page focus (if driver switches back to app)

CAPACITY ENFORCEMENT:
If driver already has active rides equal to car capacity:
- Disable [ACCEPT RIDE] buttons
- Show banner: "You've reached your capacity (3/3 active rides)"

LAYOUT:
- List view (not grid)
- Large cards with spacing
- Sticky header with tab navigation
- Pull-to-refresh on mobile

ERROR HANDLING:
- Handle race condition (two drivers accept same ride):
  - Show error: "This ride was already accepted by another driver"
  - Remove from queue
- Handle network errors gracefully
- Show retry button if fetch fails
```

---

### Prompt 13: Build Active Ride Interface

```
Create the driver's active ride interface with navigation and status updates.

CREATE FILE: app/driver/active/page.tsx

Build an active ride interface (driver has accepted ride and is completing it).

This page has 4 states based on ride status:

STATE 1: Accepted (Driver just accepted, preparing to leave)

Display:
- Rider info card:
  - Name
  - Phone (click-to-call button: [📞 Call Emily])
  - Passenger count
  - Notes (if any)
- Pickup address (large text)
- Dropoff address
- [Navigate to Pickup] button → Opens Google Maps with destination

Action button: [I'm On My Way] (large, gold)
- Updates status to 'en_route'
- Starts GPS location broadcasting

STATE 2: En Route to Pickup (Driver driving to pickup)

Display:
- Same rider info card
- Map showing:
  - Driver's current location (car icon)
  - Pickup location (blue pin)
  - Route line
  - ETA to pickup
- Distance remaining
- Estimated arrival time

GPS broadcasting:
- Send location update every 10 seconds to driver_locations table
- Include: lat, lng, heading, speed, accuracy, timestamp

Action button: [Picked Up Rider] (large, green)
- Only enable when driver is within 100 meters of pickup
- Updates status to 'picked_up'
- Records picked_up_at timestamp

STATE 3: Picked Up (Rider in car, driving to dropoff)

Display:
- Rider info (minimize to small card at top)
- Map showing:
  - Current location
  - Dropoff location (green pin)
  - Route line
  - ETA to dropoff
- Distance remaining

Continue GPS broadcasting.

Action button: [Complete Ride] (large, gold)
- Only enable when within 100 meters of dropoff
- Updates status to 'completed'
- Records completed_at timestamp
- Stops GPS broadcasting

STATE 4: Completed (Ride finished)

Display:
- Success message: "✅ Ride completed!"
- Summary:
  - Duration: "22 minutes"
  - Distance: "3.2 miles"
  - Earnings: "$0" (or points earned, Phase 2)
- Thank you message

Action button: [Back to Queue]
- Navigate back to /driver/queue

ADDITIONAL FEATURES:

CANCEL RIDE:
- [Cancel Ride] button (small, red, bottom of screen)
- Requires reason selection:
  - Rider no-show
  - Wrong address
  - Car trouble
  - Other (text input)
- Confirmation dialog
- Updates status to 'cancelled'
- Records cancellation_reason

RIDER CONTACT:
- [📞 Call] button → tel: link
- [💬 Text] button → SMS link (Phase 2)

NAVIGATION INTEGRATION:
[Navigate to Pickup] / [Navigate to Dropoff] buttons:
- Option 1: Deep link to Google Maps app: google.com/maps/dir/?api=1&destination=LAT,LNG
- Option 2 (Phase 2): Embedded turn-by-turn navigation in app

GPS LOCATION BROADCASTING:
Implement HTML5 Geolocation API:
```javascript
navigator.geolocation.watchPosition((position) => {
  // Send to database every 10 seconds
  supabase.from('driver_locations').insert({
    driver_id: currentUser.id,
    ride_id: activeRide.id,
    lat: position.coords.latitude,
    lng: position.coords.longitude,
    heading: position.coords.heading,
    speed: position.coords.speed,
    accuracy: position.coords.accuracy,
  })
})
```

PROXIMITY DETECTION:
Calculate distance from driver to pickup/dropoff:
- Use Haversine formula
- Enable buttons when within 100 meters (0.06 miles)

DATA FETCHING:
- Fetch active ride (status IN: accepted, en_route, picked_up)
- If no active ride, redirect to queue
- Subscribe to rides table for updates

ERROR HANDLING:
- GPS permission denied: Show error and disable location features
- GPS signal lost: Show warning banner
- Network disconnected: Queue actions locally, sync when reconnected

LAYOUT:
- Full-screen map view
- Info cards overlay on bottom half
- Action buttons fixed at bottom
- Safe area handling for mobile devices

ACCESSIBILITY:
- Large touch targets
- High contrast for outdoor visibility
- Voice announcements (Phase 2)
```

---

## Phase 6: Rider Portal

### Prompt 14: Build Ride Request Form

```
Create the rider's ride request form with address autocomplete.

CREATE FILE: app/rider/request/page.tsx

Build a clean, mobile-optimized ride request form:

HEADER:
- "🎯 Request a Ride"
- Subtitle: "We'll find you a safe ride home"

FORM SECTIONS:

SECTION 1: Pickup Location
- Text input with Google Places Autocomplete
- Placeholder: "Enter pickup address or place name"
- Shows autocomplete dropdown with suggestions as user types
- Icon: 📍
- [Use Current Location] button below input
  - Uses HTML5 Geolocation API
  - Reverse geocodes coordinates to address
  - Fills input with address

Implementation:
- Use Google Places Autocomplete API
- Restrict results to organization's city (from org record)
- On selection, extract:
  - formatted_address
  - lat/lng coordinates via Geocoding API
  - Validate address is within service area

SECTION 2: Dropoff Location
- Same as pickup section
- Placeholder: "Enter dropoff address or place name"
- No "current location" button (user wants to go somewhere else)

SECTION 3: Passenger Count
- Number selector (buttons 1-8)
- Visual: [1] [2] [3] [4] [5] [6] [7] [8]
- Selected number has gold background
- Default: 1
- Icon: 👥

SECTION 4: Notes (Optional)
- Text area input
- Placeholder: "Any special instructions? (e.g., 'I'll be wearing a red jacket')"
- Max length: 200 characters
- Character counter

AVAILABILITY CHECK:
Below form, show:
- "Estimated wait time: 5-10 minutes"
- "2 drivers currently available"

Calculated by:
- Query drivers with active shifts covering current time
- Query rides to see how many drivers are free
- Estimate based on queue depth

SUBMIT BUTTON:
- Large [REQUEST RIDE] button (gold, full-width)
- Disabled until both addresses selected
- Loading state during submission

FORM VALIDATION:
- Both pickup and dropoff required
- Addresses must be different
- Addresses must be within service area (check coordinates against org boundaries)
- Passenger count must be 1-8

SUBMISSION FLOW:
1. Validate form
2. Create ride record in database:
   - org_id (from current user)
   - semester_id (current active semester)
   - rider_id (current user)
   - pickup_address, pickup_lat, pickup_lng
   - dropoff_address, dropoff_lat, dropoff_lng
   - passenger_count
   - notes
   - status: 'pending'
   - requested_at: NOW()
3. If auto-dispatch enabled (Phase 2):
   - Call dispatch algorithm API
   - Assign driver immediately
4. Show success toast: "Request submitted! Finding you a driver..."
5. Navigate to /rider/track/[rideId]

ERROR HANDLING:
- Address validation errors: "Please enter a valid address"
- No drivers available: "No drivers available right now. Contact your coordinator."
- Duplicate request (submitted within last 5 minutes): "You already have a pending request"
- Network errors: "Connection failed. Please try again."

RECENT ADDRESSES:
Show "Recent Destinations" section:
- List of user's last 5 dropoff addresses
- Tap to autofill
- Stored in localStorage or database

CREATE FILE: lib/maps/autocomplete.ts

Helper functions:
- initAutocomplete(inputRef, onPlaceSelected) → Sets up Google Autocomplete
- getCurrentLocation() → Returns promise with lat/lng
- reverseGeocode(lat, lng) → Returns address from coordinates
- validateServiceArea(lat, lng, orgBounds) → Boolean check
- calculateDistance(point1, point2) → Haversine distance

GOOGLE MAPS SETUP:
Load Google Maps JavaScript API:
- Use @googlemaps/js-api-loader
- Load libraries: ['places', 'geocoding']
- API key from environment variable

LAYOUT:
- Clean, minimal design
- Large input fields (easy to tap on mobile)
- Plenty of white space
- Responsive (works on all screen sizes)
- Safe area padding for mobile notches
```

---

### Prompt 15: Build Ride Tracking Interface

```
Create the rider's real-time ride tracking interface.

CREATE FILE: app/rider/track/[rideId]/page.tsx

Build a tracking interface with different states based on ride status:

STATE 1: Pending (Waiting for driver assignment)

Display:
- Animated loading indicator
- "Finding you a driver..."
- Estimated wait time: "Usually 5-10 minutes"
- Ride details:
  - Pickup: [address]
  - Dropoff: [address]
  - Passengers: [count]
- [Cancel Request] button

Poll rides table every 5 seconds for status update.

STATE 2: Assigned (Driver assigned, not yet accepted)

Display:
- "Driver assigned!"
- Driver preview card:
  - Name: "Jake M."
  - Car: "Black Honda Civic"
  - Waiting for driver to accept...
- Same ride details as above

STATE 3: Accepted / En Route (Driver accepted and coming to pickup)

THIS IS THE MAIN TRACKING VIEW.

Display:
- Full-screen Google Map showing:
  - Driver's current location (custom car icon marker)
  - Your pickup location (blue pin marker)
  - Route line from driver to pickup
  - Auto-zoom to fit both markers

- Driver info card (overlays bottom of map):
  - Driver name: "Jake Martinez"
  - Photo/avatar
  - Car info: "Black Honda Civic • ABC 1234"
  - Rating: "⭐ 4.8 (23 rides)"
  - [📞 Call Jake] button
  - [💬 Message] button (Phase 2)

- ETA banner (prominent at top):
  - "Arriving in ~6 minutes"
  - Distance: "0.8 miles away"
  - Updates every 30 seconds

- Status timeline (below driver card):
  - ✓ Requested (8:32 PM)
  - ✓ Driver Assigned (8:34 PM)
  - ● En Route to You (8:35 PM) ← current
  - ○ Picked Up
  - ○ Completed

REAL-TIME LOCATION UPDATES:
Subscribe to driver_locations table:
```javascript
supabase
  .from('driver_locations')
  .on('INSERT', payload => {
    if (payload.new.ride_id === currentRideId) {
      updateDriverMarker(payload.new.lat, payload.new.lng)
      recalculateETA()
    }
  })
  .subscribe()
```

Update driver marker position smoothly (animate transition).

ETA CALCULATION:
Every 30 seconds:
1. Get driver's latest location from subscription
2. Call Google Distance Matrix API:
   - Origin: driver's location
   - Destination: pickup location
   - Mode: driving
   - Departure time: now (uses real-time traffic)
3. Parse response for duration_in_traffic
4. Display: "Arriving in ~X minutes"

STATE 4: Picked Up (In car, going to dropoff)

Display:
- Map showing:
  - Current location (driver + rider together)
  - Dropoff location (green pin)
  - Route to dropoff
- Minimized driver info card
- Status: "On your way to destination"
- ETA to dropoff

STATE 5: Completed (Arrived at destination)

Display:
- Success message: "✅ You've arrived safely!"
- Ride summary:
  - Duration: "22 minutes"
  - Distance: "3.2 miles"
- Driver info card
- "How was your ride with Jake?" (rating prompt)

RATING MODAL:
- Star rating selector (1-5 stars)
- Optional comment: "Any feedback?"
- [Submit Rating] button
- On submit:
  - Update rides.rating
  - Show thank you message
  - Navigate back to /rider/request

CANCEL RIDE:
- [Cancel Ride] button (visible in Pending/Assigned states)
- Confirmation dialog: "Are you sure you want to cancel?"
- On confirm:
  - Update status to 'cancelled'
  - Record cancellation_reason: "Cancelled by rider"
  - Show message: "Ride cancelled"
  - Navigate back to /rider/request

SAFETY FEATURES:
- [Share Live Location] button (Phase 2)
  - Generates shareable link friends can track
- Emergency button (Phase 2)

CREATE FILE: components/maps/TrackingMap.tsx

Reusable Google Map component for tracking:
- Props: driverLocation, pickupLocation, dropoffLocation, status
- Handles marker rendering
- Handles route drawing (Directions API)
- Auto-zoom to fit markers
- Smooth marker animation

LAYOUT:
- Mobile-first design
- Full-screen map
- Info overlays on bottom
- Sticky header with back button
- Safe area handling

DATA FETCHING:
- Fetch ride by ID from rides table
- Check rider_id matches current user (authorization)
- Subscribe to rides table for status updates
- Subscribe to driver_locations for position updates

ERROR HANDLING:
- Ride not found: Redirect to request page
- Not authorized: Show error
- Location updates stopped: Show "Last updated X minutes ago"
- Map failed to load: Show fallback text-only view
```

---

## Phase 7: Analytics Dashboard

### Prompt 16: Build Analytics Dashboard

```
Create the coordinator's analytics dashboard with charts and reports.

CREATE FILE: app/coordinator/analytics/page.tsx

Build a comprehensive analytics dashboard with multiple sections:

HEADER:
- Title: "Analytics Dashboard"
- Semester selector dropdown
- Date range picker:
  - Presets: "Last 7 Days", "Last 30 Days", "This Semester", "Custom"
  - Custom: Start date and end date inputs
- [Apply Filters] button
- [Export Report] button (generates PDF, Phase 2)

SECTION 1: KPI Summary Cards (4 cards across)

Card 1: Total Rides
- Large number: "847"
- Trend: "+12% vs last period" (with up arrow)
- Sparkline chart (mini line graph)

Card 2: Average Wait Time
- Large number: "6.2 min"
- Trend: "-8% vs last period" (with down arrow, green)
- Description: "Request to acceptance"

Card 3: Completion Rate
- Large number: "94.3%"
- Trend: "+2.1% vs last period"
- Description: "Rides completed successfully"

Card 4: Average Rating
- Large number: "4.7 ⭐"
- Trend: "+0.2 vs last period"
- Description: "Driver ratings"

DATA SOURCE:
Call database function get_ride_statistics(semester_id, start_date, end_date)

SECTION 2: Rides Over Time (Line Chart)

Chart showing daily ride volume:
- X-axis: Dates in selected range
- Y-axis: Number of rides
- Line graph with area fill
- Hover tooltip: "March 15: 42 rides"
- Toggle: Group by day / week / month

Use Chart.js or Recharts for visualization.

DATA SOURCE:
```sql
SELECT
  DATE(requested_at) as date,
  COUNT(*) as ride_count
FROM rides
WHERE semester_id = ?
  AND requested_at BETWEEN ? AND ?
GROUP BY DATE(requested_at)
ORDER BY date
```

SECTION 3: Driver Hours Leaderboard (Table)

Table columns:
- Rank (🥇 🥈 🥉 for top 3)
- Driver Name
- Total Hours
- Total Rides
- Avg Rating
- Acceptance Rate (accepted / assigned)

Sortable by any column.
Default sort: Total Hours descending.

Show top 20 drivers.
[View All Drivers] button to expand.

Highlight row if hours variance is concerning (std dev > 3 hours from mean).

DATA SOURCE:
Query driver_hours materialized view with joined stats.

SECTION 4: Peak Hours Heatmap

Grid showing ride volume by day of week × hour:
```
        8pm  9pm  10pm 11pm 12am 1am  2am  3am
Monday  ████ ████ █████████████ ████ ███
Tuesday ███  ████ ████ ████████████ ████
...
```

Color intensity = ride volume (darker = more rides).

Hover shows exact count: "Thursday 11pm: 67 rides".

DATA SOURCE:
```sql
SELECT
  EXTRACT(DOW FROM requested_at) as day_of_week,
  EXTRACT(HOUR FROM requested_at) as hour,
  COUNT(*) as ride_count
FROM rides
WHERE semester_id = ?
  AND requested_at BETWEEN ? AND ?
GROUP BY day_of_week, hour
```

Use a heatmap library or custom CSS grid with opacity-based coloring.

SECTION 5: Geographic Hotspots (Map - Phase 2)

Google Map showing:
- Heatmap of pickup locations (red density overlay)
- Heatmap of dropoff locations (green density overlay)
- Most common routes (thick lines)

DATA SOURCE:
Fetch all pickup/dropoff coordinates for date range.
Use Google Maps Heatmap Layer.

SECTION 6: Status Distribution (Pie Chart)

Pie chart showing ride status breakdown:
- Completed: 95%
- Cancelled: 4%
- In Progress: 1%

DATA SOURCE:
```sql
SELECT
  status,
  COUNT(*) as count
FROM rides
WHERE semester_id = ?
  AND requested_at BETWEEN ? AND ?
GROUP BY status
```

SECTION 7: Performance Metrics (Detail Tables)

Table 1: Average Metrics
- Average wait time (requested → accepted)
- Average ride duration (picked_up → completed)
- Average ETA accuracy (estimated vs actual)

Table 2: Driver Performance
- Top rated driver
- Most rides completed
- Lowest wait time
- Highest acceptance rate

EXPORT FUNCTIONALITY:
[Export Report] button generates:
- PDF report with all charts and tables
- CSV download of raw data
- Date range and filters in filename

Use libraries: jsPDF for PDF, PapaParse for CSV.

REAL-TIME TOGGLE:
- Toggle switch: "Auto-refresh (30s)"
- When enabled, refresh data every 30 seconds
- Show last updated timestamp

CREATE FILE: lib/analytics/queries.ts

Helper functions:
- getRideStatistics(semesterId, startDate, endDate)
- getDriverLeaderboard(semesterId)
- getPeakHoursData(semesterId, startDate, endDate)
- getStatusDistribution(semesterId, startDate, endDate)

LAYOUT:
- Responsive grid (2 columns on desktop, 1 on mobile)
- Cards with elevation and borders
- Professional color scheme
- Charts use brand colors (navy, gold)

LOADING STATES:
- Skeleton loaders for each section
- Progressive loading (KPIs first, then charts)

ERROR HANDLING:
- Handle empty data (no rides in date range)
- Chart fallbacks if library fails
- Network error retry buttons
```

---

## Phase 8: Polish & Deployment

### Prompt 17: Build Landing Page

```
Create a professional landing page for the Fulcrum application.

CREATE FILE: app/page.tsx (root landing page)

Build a marketing landing page with the following sections:

SECTION 1: Hero
- Large headline: "Stop the GroupMe Chaos. Start Safe, Reliable DD Operations."
- Subheadline: "Fulcrum is the designated driver management platform built for Greek Life."
- Two CTA buttons:
  - [Get Started Free] (large, gold) → /signup
  - [See How It Works] (outline) → Scroll to demo section
- Hero image/illustration: Dashboard mockup or app screenshots
- Background: Navy blue gradient

SECTION 2: Problem Statement
- "The Problem with Phone-Based DD Coordination"
- 3-4 pain points with icons:
  - 💬 GroupMe spam overwhelms coordinators
  - ⏰ Riders wait indefinitely without updates
  - 😵 Drivers juggle duplicate requests
  - 📊 No data to improve operations

SECTION 3: Solution Overview
- "How Fulcrum Solves DD Operations"
- 4 key features with icons and descriptions:
  - 🚗 Automated Dispatch (Smart assignment algorithm)
  - 📍 Live GPS Tracking (Real-time driver location)
  - 📊 Analytics Dashboard (Hours tracking, utilization metrics)
  - 👥 Multi-Portal System (Coordinator, Driver, Rider, Admin)

SECTION 4: How It Works (Step-by-step)
- Visual timeline with 4 steps:
  1. Coordinator sets up shifts → Screenshot of shift grid
  2. Rider requests ride → Screenshot of request form
  3. Driver accepts and navigates → Screenshot of active ride
  4. Coordinator monitors operations → Screenshot of dashboard

SECTION 5: Features Grid
- 3 columns × 3 rows of features:
  - Shift Management
  - Real-Time Tracking
  - Driver Approval
  - Analytics & Reports
  - Mobile Optimized
  - Automated Dispatch
  - Safety Features
  - Hour Balancing
  - Email Notifications

Each with icon and 1-sentence description.

SECTION 6: Social Proof (Phase 2)
- Testimonials from pilot chapters
- Logos of universities using Fulcrum
- Statistics: "500+ rides completed, 4.8⭐ average rating"

SECTION 7: Pricing
- 3 tiers:
  - Small: 50-100 members ($800/semester)
  - Medium: 100-200 members ($1,200/semester)
  - Large: 200+ members ($1,500/semester)
- Features comparison table
- [Choose Plan] buttons

SECTION 8: CTA (Call-to-Action)
- "Ready to Transform Your DD Operations?"
- [Start Free Trial] button (large)
- "No credit card required • Setup in minutes"

FOOTER:
- Links: About, Features, Pricing, Contact, Privacy, Terms
- Social media icons (placeholder)
- Copyright notice

STYLING:
- Modern, clean design
- Navy blue and gold brand colors
- High-quality graphics and screenshots
- Responsive (mobile, tablet, desktop)
- Smooth scroll animations (use Framer Motion)

CREATE FILE: components/landing/Hero.tsx
CREATE FILE: components/landing/FeatureCard.tsx
CREATE FILE: components/landing/HowItWorks.tsx

Component library for landing page sections.

SEO OPTIMIZATION:
- Add metadata in layout.tsx:
  - Title: "Fulcrum - DD Management Platform for Greek Life"
  - Description: "Stop the GroupMe chaos. Automated dispatch, GPS tracking, and analytics for fraternity & sorority designated driver operations."
  - OG image for social sharing
- Structured data (JSON-LD) for organization/product

ACCESSIBILITY:
- Semantic HTML
- Alt text for all images
- ARIA labels for interactive elements
- Keyboard navigation support
```

---

### Prompt 18: Deployment and Production Setup

```
Prepare the Fulcrum application for production deployment on Vercel.

STEP 1: Environment Variables

Create production environment variables in Vercel dashboard:
- NEXT_PUBLIC_SUPABASE_URL (from Supabase project settings)
- NEXT_PUBLIC_SUPABASE_ANON_KEY (from Supabase project API settings)
- NEXT_PUBLIC_GOOGLE_MAPS_API_KEY (from Google Cloud Console)
- NEXT_PUBLIC_APP_URL (your Vercel deployment URL)

Add these same variables to .env.local for local development.

STEP 2: Supabase Configuration

In Supabase project settings:
- Add Vercel deployment URL to "Redirect URLs" (for auth)
- Add Vercel URL to "Site URL"
- Configure email templates:
  - Confirmation email (signup verification)
  - Reset password email
  - Invite email (for adding users)
- Set up email provider (SendGrid, Mailgun, or Supabase default)

STEP 3: Google Maps API Restrictions

In Google Cloud Console:
- Restrict API key to production domain (your-app.vercel.app)
- Enable only required APIs:
  - Maps JavaScript API
  - Geocoding API
  - Distance Matrix API
  - Places API
- Set HTTP referrer restrictions
- Set quota limits to prevent abuse

STEP 4: Vercel Deployment

Initialize Vercel project:
```bash
npm install -g vercel
vercel login
vercel
```

Follow prompts:
- Link to existing Vercel project or create new
- Set project name: "fulcrum"
- Select Next.js framework
- Use default build settings

Deploy to production:
```bash
vercel --prod
```

STEP 5: Database Migrations

Run production database setup:
1. Go to Supabase SQL Editor
2. Run the complete schema from docs/ARCHITECTURE.md
3. Verify all tables, indexes, and RLS policies are created
4. Run seed data script (if applicable)
5. Test that RLS policies work correctly

STEP 6: Performance Optimization

Optimize for production:
- Enable Next.js Image Optimization
- Configure caching headers
- Set up Vercel Analytics
- Enable compression

Add to next.config.js:
```javascript
module.exports = {
  images: {
    domains: ['your-supabase-project.supabase.co'],
  },
  compiler: {
    removeConsole: process.env.NODE_ENV === 'production',
  },
}
```

STEP 7: Error Monitoring

Set up error tracking (optional):
- Install Sentry: npm install @sentry/nextjs
- Configure Sentry.io project
- Add DSN to environment variables
- Test error reporting

STEP 8: Custom Domain (Optional)

Add custom domain in Vercel:
1. Go to project settings → Domains
2. Add domain: app.fulcrum.com (or your domain)
3. Configure DNS records as instructed
4. Wait for SSL certificate provisioning

Update environment variables:
- NEXT_PUBLIC_APP_URL → https://app.fulcrum.com

STEP 9: Testing Checklist

Test all critical flows in production:
- [ ] User signup and email verification
- [ ] User login and session persistence
- [ ] Role-based access control (try accessing wrong portal)
- [ ] Create semester and generate shifts
- [ ] Approve driver
- [ ] Request ride (end-to-end: request → assign → accept → complete)
- [ ] Live tracking (driver location updates)
- [ ] Real-time subscriptions (queue updates, dashboard)
- [ ] Analytics dashboard loads with data
- [ ] Mobile responsive design
- [ ] Google Maps loads correctly

STEP 10: Documentation

Update README.md with:
- Production URL
- Deployment instructions
- Environment setup guide
- Troubleshooting section

Create DEPLOYMENT.md with:
- Vercel deployment process
- Environment variable reference
- Rollback procedure
- Monitoring and logs access

STEP 11: Security Checklist

Verify security measures:
- [ ] RLS policies enabled on all tables
- [ ] API keys restricted to production domain
- [ ] No secrets in client-side code
- [ ] HTTPS enforced
- [ ] CORS configured correctly
- [ ] Rate limiting on API routes (optional)
- [ ] Input validation on all forms
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS protection (React escaping + CSP headers)

STEP 12: Launch Preparation

Before launch:
- Create test organization and users
- Document admin processes
- Prepare onboarding guide for coordinators
- Set up support email
- Create demo video/walkthrough
- Prepare FAQ document

OPTIONAL: Set Up Staging Environment

Create staging branch and deploy:
```bash
git checkout -b staging
vercel --prod
```

Configure separate Supabase project for staging.
Use staging for testing before production releases.

MONITORING:

Set up monitoring:
- Vercel Analytics (free tier)
- Supabase Dashboard (connection pool, query performance)
- Google Maps API usage (quota monitoring)
- Uptime monitoring (UptimeRobot or similar)

CONGRATULATIONS! 🎉

Your Fulcrum application is now deployed and ready for pilot users.

Next steps:
1. Onboard first pilot chapter
2. Gather feedback
3. Iterate on features
4. Scale to more chapters
```

---

## Testing Checklist

Use this checklist to verify each feature works correctly:

### Authentication
- [ ] User can sign up with email/password
- [ ] Email verification email is sent
- [ ] User can log in after verification
- [ ] User is redirected to correct portal based on role
- [ ] User cannot access other role's portals
- [ ] Logout works and clears session
- [ ] Password reset flow works

### Coordinator Portal
- [ ] Dashboard loads with correct KPIs
- [ ] Live operations map shows active rides
- [ ] Can create new semester
- [ ] Can generate shifts for semester
- [ ] Can assign drivers to shifts via drag-and-drop
- [ ] Shift validation prevents double-booking
- [ ] Can approve driver criteria
- [ ] Analytics dashboard shows charts and data
- [ ] Can export driver hours report

### Driver Portal
- [ ] Dashboard shows current shift status
- [ ] Queue shows assigned rides
- [ ] Can accept ride from queue
- [ ] Active ride shows navigation button
- [ ] Can update status (On My Way, Picked Up, Complete)
- [ ] GPS location broadcasts every 10 seconds
- [ ] Can cancel ride with reason
- [ ] Hours tracking updates correctly

### Rider Portal
- [ ] Can request ride with address autocomplete
- [ ] Form validation works (required fields, valid addresses)
- [ ] Ride request creates database record
- [ ] Can track ride on map with driver location
- [ ] ETA updates as driver approaches
- [ ] Can see driver info (name, car, phone)
- [ ] Can rate driver after completion
- [ ] Can cancel pending ride

### Real-Time Features
- [ ] New ride appears in driver queue instantly
- [ ] Driver location updates on rider tracking map
- [ ] Coordinator dashboard updates when ride status changes
- [ ] Toast notifications appear for new assignments

### Google Maps Integration
- [ ] Autocomplete suggests addresses
- [ ] Maps load correctly with markers
- [ ] Route lines display between locations
- [ ] ETA calculations work
- [ ] Navigation deep links open Google Maps

### Database & Security
- [ ] RLS policies prevent unauthorized access
- [ ] Users can only see data from their organization
- [ ] Drivers can only accept their assigned rides
- [ ] Materialized view updates when data changes

---

## Tips for Success

### 1. Work in Order
Follow the phases sequentially. Each phase builds on the previous one. Don't skip ahead.

### 2. Test Incrementally
After each prompt, test that the feature works before moving on. Fix issues immediately.

### 3. Use Cursor/Claude Code Effectively
- Paste prompts exactly as written
- Let the AI work autonomously
- Review the generated code before accepting
- Ask follow-up questions if something is unclear

### 4. Commit Frequently
```bash
git add .
git commit -m "Completed Phase X: [description]"
```

### 5. Read the Documentation
Reference docs/ARCHITECTURE.md and docs/PRODUCT_SPEC.md for detailed specifications.

### 6. Handle Errors Gracefully
Every feature should have:
- Loading states (skeletons)
- Error states (retry buttons)
- Empty states (helpful messages)

### 7. Mobile-First Design
Test on mobile frequently. Most users (especially drivers and riders) will use phones.

---

## Common Issues & Solutions

### Issue: Supabase Types Not Generating
**Solution**: Make sure Supabase CLI is installed and linked to your project. Run `npx supabase link` first.

### Issue: Google Maps Not Loading
**Solution**: Check API key is correct and Maps JavaScript API is enabled in Google Cloud Console. Verify domain restrictions.

### Issue: Real-Time Subscriptions Not Working
**Solution**: Verify RLS policies allow the user to SELECT from the table. Check Realtime is enabled in Supabase settings.

### Issue: Authentication Redirect Loop
**Solution**: Check middleware.ts logic. Ensure redirect URLs are configured in Supabase settings.

### Issue: CORS Errors
**Solution**: Verify Supabase project has your Vercel URL in allowed domains. Check Next.js API routes aren't blocking requests.

### Issue: TypeScript Errors
**Solution**: Run `npm run build` to check for type errors. Fix types in database.types.ts if schema changed.

---

## Time Breakdown by Phase

| Phase | Tasks | Estimated Time |
|-------|-------|----------------|
| **Phase 1: Setup** | Prompts 1-3 | 1 hour |
| **Phase 2: Database** | Prompts 4-5 | 2 hours |
| **Phase 3: Auth** | Prompts 6-7 | 2 hours |
| **Phase 4: Coordinator** | Prompts 8-10 | 3 hours |
| **Phase 5: Driver** | Prompts 11-13 | 2.5 hours |
| **Phase 6: Rider** | Prompts 14-15 | 2 hours |
| **Phase 7: Analytics** | Prompt 16 | 1.5 hours |
| **Phase 8: Polish** | Prompts 17-18 | 2 hours |
| **TOTAL** | 18 prompts | **16 hours** |

*Note: Times are estimates. Actual time may vary based on experience level and debugging needs.*

---

## Build Options

### Option 1: Weekend Warrior (2 days)
- Day 1: Phases 1-4 (Setup through Coordinator) → 8 hours
- Day 2: Phases 5-8 (Driver through Deployment) → 8 hours

### Option 2: Slow & Steady (1 week)
- Mon: Phase 1-2 (Setup + Database)
- Tue: Phase 3 (Auth)
- Wed: Phase 4 (Coordinator)
- Thu: Phase 5 (Driver)
- Fri: Phase 6 (Rider)
- Sat: Phase 7 (Analytics)
- Sun: Phase 8 (Polish + Deploy)

### Option 3: MVP First (Minimum Viable Product)
Focus on core functionality first:
- Phases 1-3 (Setup, Database, Auth)
- Prompts 8, 11, 14 (Core dashboards only)
- Manual dispatch (skip auto-assignment)
- Basic tracking (skip analytics)
- Deploy and test with one pilot chapter
- Add remaining features based on feedback

---

**Ready to Build?** 🚀

Start with Phase 1, Prompt 1. Copy the prompt, paste into your AI coding assistant, and let it work!

Good luck building Fulcrum! 🎯
