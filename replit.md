# HON KOTAB+ - Digital Library Platform

## Overview

HON KOTAB+ is a digital library platform that enables users to discover, read, and publish books. The application provides a reading-focused experience inspired by Apple Books, Goodreads, and Medium, featuring book discovery, an immersive reading interface, and content publishing capabilities.

The platform allows users to browse books by genre, search for specific titles, view featured books, and read content in an optimized reading interface. Users can also publish their own books by uploading cover images and text content.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Routing**: React with TypeScript using Wouter for client-side routing. The application follows a component-based architecture with a single-page application (SPA) pattern.

**UI Component System**: Utilizes shadcn/ui components (based on Radix UI primitives) with a custom design system defined in Tailwind CSS. The design follows the "new-york" style variant with neutral base colors and CSS variables for theming.

**State Management**: TanStack Query (React Query) handles server state management, data fetching, and caching. The query client is configured with infinite stale time and disabled automatic refetching to optimize performance.

**Styling Approach**: Tailwind CSS with custom design tokens defined through CSS variables. The design system implements a sophisticated typography hierarchy with serif fonts (Literata/Lora) for reading content and sans-serif fonts (Inter/Open Sans) for UI elements. Supports light/dark modes through CSS variable theming.

**Key Design Patterns**:
- Component composition with shadcn/ui primitives
- Custom hover and active state elevations using CSS utility classes
- Responsive grid layouts for book displays (2 columns on mobile, up to 6 on desktop)
- Reading-optimized layouts with max-width containers (max-w-3xl for reading interface)

### Backend Architecture

**Server Framework**: Express.js running in Node.js with TypeScript. The server follows a simple REST API pattern.

**Development Setup**: Vite middleware integration for hot module replacement during development. Production builds use esbuild for server bundling and Vite for client bundling.

**API Design**: RESTful endpoints under `/api` prefix:
- `GET /api/books` - List books with optional genre/search filters
- `GET /api/books/:id` - Get single book details
- `POST /api/books` - Create new book (with validation)

**Data Validation**: Zod schemas for runtime type validation with drizzle-zod integration for database schema validation. Validation errors are converted to human-readable messages using zod-validation-error.

**Storage Strategy**: Currently implements in-memory storage (`MemStorage`) with interface-based design (`IStorage`) allowing for easy database migration. The storage layer includes seed data for development/demonstration.

### Data Storage

**ORM**: Drizzle ORM configured for PostgreSQL with schema definitions in TypeScript.

**Database Schema**:
- `users` table: id (UUID), username (unique), password
- `books` table: id (UUID), title, author, description, genre, coverUrl, content

**Migration Strategy**: Drizzle Kit configured with migration output to `./migrations` directory. Database credentials sourced from `DATABASE_URL` environment variable.

**Current Implementation Note**: The application currently uses in-memory storage for development. The Drizzle configuration and schemas are prepared for PostgreSQL migration, but the database connection is not yet active.

### Authentication and Authorization

Currently not implemented. User schema exists in the database design but authentication/session management is not active.

## External Dependencies

### UI Component Libraries
- **Radix UI**: Comprehensive collection of unstyled, accessible UI primitives (dialogs, dropdowns, popovers, etc.)
- **shadcn/ui**: Pre-built component patterns using Radix UI with Tailwind styling
- **Lucide React**: Icon library for UI elements
- **React Icons**: Additional icon sets (specifically using Simple Icons for social media)

### Database & ORM
- **Drizzle ORM**: TypeScript ORM for database operations
- **@neondatabase/serverless**: Serverless PostgreSQL driver (prepared for Neon database)
- **connect-pg-simple**: PostgreSQL session store (for future session management)

### Form Handling & Validation
- **React Hook Form**: Form state management and validation
- **Zod**: Schema validation library
- **@hookform/resolvers**: Integration between React Hook Form and Zod

### Utilities
- **clsx & tailwind-merge**: CSS class name manipulation
- **class-variance-authority**: Component variant management
- **date-fns**: Date formatting and manipulation
- **embla-carousel-react**: Carousel/slider functionality

### Development Tools
- **Vite**: Build tool and development server
- **Replit Plugins**: Development environment integration (@replit/vite-plugin-runtime-error-modal, cartographer, dev-banner)
- **TypeScript**: Type safety and developer experience
- **ESBuild**: Fast JavaScript bundler for production server code

### File Processing
The application implements client-side file processing for book publishing:
- Cover images converted to base64 data URIs
- Text content extracted from uploaded files
- No external cloud storage or CDN currently configured