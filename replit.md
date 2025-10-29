# WorkE4a - Freelancing & Learning Platform

## Overview

WorkE4a is a full-stack web application that combines freelancing marketplace functionality with an online learning platform. The application enables freelancers to find and bid on projects, clients to post projects and hire freelancers, and instructors to create and sell courses while students can enroll and learn new skills. The platform features a modern, responsive UI with support for multiple languages and themes, built with a focus on trust, professionalism, and user experience.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- React 18+ with TypeScript for type safety and developer experience
- Vite as the build tool and development server for fast HMR and optimized builds
- Wouter for lightweight client-side routing
- TanStack Query (React Query) for server state management and data fetching
- Tailwind CSS for utility-first styling with custom design system

**UI Component System:**
- shadcn/ui component library (Radix UI primitives) for accessible, customizable components
- Custom design system based on "New York" style variant
- Theme support (light/dark mode) via React Context
- Multi-language support (English, Spanish, French, Hindi) via React Context
- Typography system using Inter (interface) and Outfit (headings) from Google Fonts

**State Management Approach:**
- Authentication state managed through AuthContext with React Query integration
- Theme preferences stored in localStorage and managed via ThemeContext
- Language preferences managed via LanguageContext
- Server state cached and synchronized using TanStack Query with custom configuration

**Design Philosophy:**
- Trust-first design inspired by platforms like Upwork and Udemy
- Responsive layouts with mobile-first approach
- Consistent spacing system using Tailwind units (2, 4, 6, 8, 12, 16)
- Card-based UI with hover states and elevation effects
- Professional yet approachable aesthetic with balanced information density

### Backend Architecture

**Technology Stack:**
- Node.js with Express.js for RESTful API server
- TypeScript for type safety across the stack
- Passport.js with Local Strategy for session-based authentication
- In-memory session store (MemoryStore) for development

**Authentication & Authorization:**
- Password hashing using scrypt with salt for security
- Session-based authentication with configurable session secrets
- Role-based access control (freelancer, client, instructor, "both" hybrid role)
- Middleware functions for route protection (`requireAuth`, `requireRole`)
- Session cookies with 7-day expiration

**API Design:**
- RESTful endpoints organized by resource type (auth, projects, bids, courses, enrollments)
- Consistent error handling with appropriate HTTP status codes
- Request validation using Zod schemas derived from Drizzle ORM models
- Response enrichment (joining related data for reduced client-side requests)

**Data Layer Abstraction:**
- Storage interface pattern (`IStorage`) for database operations
- Currently implemented with in-memory storage (development/demo)
- Designed for easy migration to PostgreSQL with Drizzle ORM
- Separation of concerns between route handlers and data access

### Database Architecture

**ORM & Schema:**
- Drizzle ORM configured for PostgreSQL dialect
- Type-safe schema definitions shared between client and server
- Zod schema generation from Drizzle models for runtime validation
- UUID primary keys with database-generated defaults

**Data Model:**
- **Users**: Authentication, profile info, role assignment, skills, verification status
- **Projects**: Client-posted work with budget, skills required, status tracking
- **Bids**: Freelancer proposals with budget, delivery time, approval workflow
- **Courses**: Instructor-created content with pricing, categories, ratings, enrollment counts
- **Enrollments**: Student-course relationships with progress tracking

**Relationships:**
- Projects reference Users (client relationship)
- Bids reference both Projects and Users (freelancer relationship)
- Courses reference Users (instructor relationship)
- Enrollments reference both Users (student) and Courses

### Build & Deployment

**Development Workflow:**
- TypeScript compilation checking without emit (type-only validation)
- Vite dev server with HMR for rapid frontend development
- Express server with auto-reload via tsx
- Shared schema types between client and server for consistency

**Production Build:**
- Vite builds optimized client bundle to `dist/public`
- esbuild bundles server code to `dist/index.js` with ESM format
- Static file serving of built client assets
- Environment-based configuration (NODE_ENV, DATABASE_URL, SESSION_SECRET)

**Code Organization:**
- Monorepo structure with client, server, and shared directories
- Path aliases configured (`@/`, `@shared/`, `@assets/`) for clean imports
- Component library with examples for documentation and testing
- Separation of concerns: routes, middleware, storage, authentication

## External Dependencies

### UI & Component Libraries
- **Radix UI**: Headless, accessible component primitives (accordion, dialog, dropdown, etc.)
- **shadcn/ui**: Pre-styled component library built on Radix UI
- **Lucide React**: Icon library for consistent iconography
- **cmdk**: Command palette component for search/navigation
- **Embla Carousel**: Carousel/slider functionality

### Data Fetching & Forms
- **TanStack Query**: Server state management, caching, and synchronization
- **React Hook Form**: Form state management with validation
- **Zod**: Schema validation and type inference
- **@hookform/resolvers**: Integration between React Hook Form and Zod

### Styling & Utilities
- **Tailwind CSS**: Utility-first CSS framework
- **class-variance-authority**: Variant-based component styling
- **clsx & tailwind-merge**: Conditional class name utilities
- **date-fns**: Date manipulation and formatting

### Database & ORM
- **Drizzle ORM**: Type-safe SQL ORM for PostgreSQL
- **drizzle-zod**: Automatic Zod schema generation from Drizzle schemas
- **@neondatabase/serverless**: Serverless PostgreSQL driver (configured for Neon)
- **drizzle-kit**: Migration and schema management tools

### Authentication & Sessions
- **Passport.js**: Authentication middleware
- **passport-local**: Username/password authentication strategy
- **express-session**: Session middleware for Express
- **connect-pg-simple**: PostgreSQL session store (for production use)
- **memorystore**: In-memory session store (for development)

### Development Tools
- **Vite**: Frontend build tool and dev server
- **esbuild**: Fast JavaScript bundler for server code
- **tsx**: TypeScript execution for Node.js
- **TypeScript**: Static type checking
- **@replit/vite-plugin-***: Replit-specific development plugins (error overlay, cartographer, dev banner)

### Font Integration
- **Google Fonts**: Inter and Outfit font families loaded via HTML link tag