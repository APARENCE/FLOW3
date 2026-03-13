# Renault-Terminal Tlog Logistics Dashboard Design Guidelines

## Design Approach: Enterprise Data Command Center

**Selected Framework:** Fluent Design System principles + Linear's refined minimalism + Vercel's dashboard sophistication

**Core Principles:**
- Maximum information density without visual clutter
- Numerical prominence for KPIs and metrics
- Purposeful micro-interactions for state changes only
- Enterprise-grade professionalism through consistent structure
- Real-time data as primary interface focus

---

## Typography System

**Font Stack:** Inter (Google Fonts CDN)
- Dashboard Title: 2rem / 700 weight
- Section Headers: 1.25rem / 600 weight
- Large Metrics: 3.5rem / 700 weight (hero numbers)
- Card Titles: 1rem / 600 weight
- Body/Data: 0.875rem / 500 weight
- Metadata/Timestamps: 0.75rem / 400 weight

**Principle:** Oversized numerical data, compact labels. Create hierarchy through scale and weight, not color.

---

## Layout Architecture

**Spacing Primitives:** Tailwind units of 4, 6, 8, 16 (p-4, gap-6, m-8, py-16)
- Card padding: p-6
- Grid gaps: gap-6
- Page margins: px-8 py-6
- Section spacing: space-y-8

**Grid Structure:**
```
Desktop (4-column responsive):
- Top Status Bar: Full-width with 4 key metrics (grid-cols-4)
- Operations Grid: 3-column for primary modules (lg:grid-cols-3)
- Analytics Section: 2-column charts/tables (lg:grid-cols-2)
- Activity Feed: Sidebar column (fixed right, 320px width)

Tablet (md): 2-column (md:grid-cols-2)
Mobile: Single column stack (grid-cols-1)
```

**Container:** max-w-[1600px] mx-auto for wide-screen optimization

---

## Component Library

### Navigation Header
- Fixed position with border-b separator
- Left: Renault logo + "Terminal Tlog" wordmark + breadcrumb trail
- Center: Global search bar (w-96)
- Right: Notification bell (with badge count) + user avatar + settings gear
- Height: 64px, backdrop-blur-sm on scroll

### Metric Dashboard Cards (Top Priority Elements)

**KPI Cards (4 across top):**
- Structure: Icon (top-left, 40px) + Large Number (center) + Label (below) + Trend (small percentage with arrow)
- Rounded: rounded-xl
- Elevation: shadow-md
- Grid: grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6

**Card Types:**
1. Active Shipments (truck icon)
2. On-Time Delivery Rate (clock icon)
3. Fleet Utilization (chart icon)
4. Daily Throughput (package icon)

### Data Visualization Modules

**Shipment Status Timeline (Horizontal):**
- Multi-stage progress visualization
- Stages: Scheduled → In Transit → At Terminal → Delivered
- Show counts per stage with connecting lines
- Icons from Heroicons (CDN): truck, location-marker, flag

**Route Efficiency Map:**
- Large card with embedded map visualization (Mapbox GL or static map with overlays)
- Pin markers for active locations
- Route polylines
- Compact legend overlay (top-right corner)

**Performance Charts:**
- Line chart: 7-day delivery trends (Chart.js library)
- Bar chart: Hourly terminal activity
- Gradient fills beneath lines
- Grid: subtle, minimal stroke
- Interactive tooltips on hover

### Operations Table
- Real-time shipment tracking grid
- Columns: Tracking #, Route, Status Badge, ETA, Driver, Vehicle, Actions
- Fixed header on scroll (sticky top-0)
- Row height: 56px for scanability
- Alternating row backgrounds
- Status badges: rounded-full px-3 py-1 with status-specific styling
- Action menu: three-dot icon triggering dropdown

### Activity Feed (Sidebar)
- Fixed right panel (320px wide, hidden on mobile)
- Live event stream: "Shipment #TL-4829 departed Terminal B"
- Timestamp + event type icon + description
- Grouped by time periods (Last Hour, Today, Yesterday)
- Scrollable with max-height constraint

### Quick Action Toolbar
- Floating bottom-right position (fixed)
- Primary actions: Create Shipment, Generate Report, Export Data
- Main button: Large rounded-full with icon
- Secondary actions: Radial menu on click
- Backdrop blur on action menu overlay

### Status Indicators
- Real-time pulse animation for "Live" badge (top-right of header)
- System health indicator: Green dot + "All Systems Operational"
- Critical alerts: Banner at page top with dismissible X

---

## Chart & Data Components

**Chart Specifications:**
- Library: Chart.js or Recharts (CDN)
- Interaction: Tooltips on hover, no click actions
- Grid lines: 0.5 opacity, minimal
- Animation: 400ms ease transitions on data updates
- Responsive: Reduce visible data points on mobile

**Table Features:**
- Sortable columns (click header to sort)
- Row selection checkboxes (left column)
- Batch actions toolbar appears when rows selected
- Pagination footer: 25/50/100 items per page

---

## Visual Treatments

**Cards & Elevation:**
- Primary cards: shadow-md, rounded-xl
- Nested components: shadow-sm, rounded-lg
- Hover lift: translate-y-[-2px] with 150ms transition
- No excessive depth - maintain clean, flat aesthetic

**Borders & Dividers:**
- Card borders: border border-slate-200 (placeholder reference)
- Section dividers: border-b with reduced opacity
- Table cells: border-b on rows only

**Animations (Minimal):**
- Live badge pulse: 2s infinite
- Number count-up: 800ms on metric updates
- Chart transitions: 400ms ease
- Table row hover: background change 100ms
- NO scroll-triggered animations

---

## Responsive Behavior

**Breakpoints:**
- Mobile (<768px): Hide sidebar, stack all cards, simplify charts to essential data
- Tablet (768-1024px): 2-column grid, collapsible sidebar
- Desktop (>1024px): Full 4-column layout with persistent sidebar

**Mobile Adaptations:**
- Bottom navigation bar replaces sidebar
- Swipe-enabled chart navigation
- Condensed table view (show only critical columns)
- Hamburger menu for header actions

---

## Images & Icons

**No Hero Image** - This is an operational dashboard focused on real-time data and efficiency.

**Icon System:**
- Heroicons (CDN) for all UI elements
- Icons: truck, map, chart-bar, clock, user-group, cog, bell, search
- Size: 24px standard, 40px for card headers
- Stroke width: 2

**Supporting Graphics:**
- Map visualization in Route Efficiency module (static or Mapbox)
- Empty states: Centered illustration (simple line-art truck/warehouse) + "No active shipments" message
- Company logo in header (SVG, max 120px width)

---

## Accessibility & States

**Loading States:**
- Skeleton loaders for cards/tables: animated shimmer
- Chart placeholders: gray rectangles with pulse animation

**Error Handling:**
- Alert banner (top of page, dismissible)
- Inline error messages below failed chart loads

**Interaction Standards:**
- All buttons: min 44px touch target
- Keyboard navigation: Visible focus rings (ring-2)
- ARIA labels on all icon buttons and status badges
- Live regions for metric updates (screen reader announcements)

**State Variants:**
- Success: Green checkmark icon + toast notification (top-right)
- Warning: Amber alert icon + persistent banner
- Error: Red X icon + inline message + retry action

---

**Color Palette Note:** The design uses a professional slate foundation with primary blue accents. Color specifications provided separately for implementation.