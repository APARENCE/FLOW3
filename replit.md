# Operação Spot Renault-Terminal Tlog - Yard Management System

## Overview

Operação Spot Renault-Terminal Tlog is a logistics yard management application designed for tracking vehicle/container inventory. The system allows users to import Excel spreadsheets containing yard data, monitor stock levels, track entries/exits, and visualize occupancy through a dashboard with charts and statistics.

The application is built for managing a Renault yard (referenced as "cheios tlog atendimento renault"), processing spreadsheet data to track:
- Vehicles currently in stock (full/occupied spaces)
- Entries and exits
- Scheduled arrivals
- Status distributions across different workflow states

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: TanStack React Query for server state, local React state for UI
- **Styling**: Tailwind CSS with shadcn/ui component library (New York style variant)
- **Charts**: Recharts for data visualization (bar charts, pie charts)
- **Build Tool**: Vite with path aliases (@/, @shared/, @assets/)

The frontend follows a page-based structure with three main views:
1. Dashboard - Stats cards, occupancy metrics, movement/status charts
2. Stock - Searchable/filterable table of inventory items
3. Upload - Drag-and-drop Excel file import with history

### Backend Architecture
- **Framework**: Express.js with TypeScript
- **Runtime**: Node.js with tsx for development
- **API Design**: RESTful endpoints defined in shared/routes.ts with Zod schemas for validation
- **File Handling**: Multer for multipart/form-data uploads, xlsx library for Excel parsing

The server uses a storage abstraction layer (`IStorage` interface) that wraps database operations, making it easy to swap implementations.

### Data Storage
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Schema Location**: shared/schema.ts (shared between client and server)
- **Migrations**: Drizzle Kit with migrations output to /migrations folder

Database tables:
- `import_logs` - Tracks file upload history with row counts and status
- `stock_items` - Individual vehicles/containers with status, dates, and metadata
- `yard_settings` - Key-value configuration store (e.g., total capacity)

### Shared Code Pattern
The `/shared` directory contains code used by both frontend and backend:
- `schema.ts` - Drizzle table definitions and Zod insert schemas
- `routes.ts` - API endpoint definitions with request/response Zod schemas

This pattern ensures type safety across the full stack.

### Build Configuration
- Development: Vite dev server with HMR proxied through Express
- Production: Vite builds to dist/public, esbuild bundles server to dist/index.cjs
- The build script bundles select dependencies to reduce cold start times

## External Dependencies

### Database
- **PostgreSQL** - Primary data store (required via DATABASE_URL environment variable)
- **connect-pg-simple** - Session storage (available but not currently used for auth)

### Excel Processing
- **xlsx** - Parses uploaded .xlsx/.xls files to extract yard data

### UI Components
- **Radix UI** - Comprehensive set of accessible primitives (dialog, select, tabs, etc.)
- **Lucide React** - Icon library
- **date-fns** - Date formatting utilities
- **class-variance-authority** - Component variant management for shadcn/ui

### Development Tools
- **Replit plugins** - Runtime error overlay, cartographer, dev banner (development only)