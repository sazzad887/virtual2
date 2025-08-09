# Overview

VIRTUAL is a unique social media platform that requires users to demonstrate their authentic skills and interests through mandatory content creation during the account creation process itself. The platform begins with email authentication, then requires users to prove their claimed interests by posting authentic videos/audio (singing for music, workout videos for gym, cooking videos for food, etc.) as part of account registration, not as optional onboarding. 

Key features include:
- **Email Authentication First**: Users must connect via email before accessing any onboarding features
- **Voice Name Recording**: Users record their name during account setup so others can hear proper pronunciation
- **Real-time Photo Capture**: Users must take a permanent profile photo using their device camera during account setup
- **Mandatory Proof Creation**: Minimum 4 interests must be selected with authentic demonstration content
- **Record/Upload Options**: Content creation offers three options - record video, record audio, or upload files
- **Personality Showcase Profiles**: Content displayed as verified identity portfolios rather than traditional feeds
- **Replacement-Only System**: Users can replace activities but cannot delete them to maintain authentic identity
- **Subjective Content Requirements**: All posts require detailed purpose and meaning explanations
- **Complete Onboarding Gate**: Users cannot access platform until ALL mandatory demonstrations are completed

The platform enforces "no fake claims allowed" through mandatory authentication requirements during account setup, built with React, Express, and PostgreSQL.

## Recent Changes (January 2025)
- **Added Email-First Authentication**: Platform now requires email connection before accessing any onboarding features
- **Fixed Navigation Bug**: Users now stay in onboarding flow instead of being redirected to feed during content creation
- **Added Real Camera Functionality**: Implemented actual camera access for mandatory profile photo capture with live preview
- **Enhanced Content Creation**: Added three clear options (Record Video, Record Audio, Upload File) within onboarding flow
- **Strict Onboarding Enforcement**: Users cannot access any platform features until completing all mandatory demonstrations
- **Progress Tracking**: Shows completion status (e.g., "2/4 demonstrations completed") throughout onboarding

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool
- **Routing**: Wouter for client-side routing with view-based navigation
- **State Management**: TanStack Query (React Query) for server state management and caching
- **UI Components**: shadcn/ui component library with Radix UI primitives
- **Styling**: Tailwind CSS with custom design tokens and CSS variables
- **Forms**: React Hook Form with Zod validation resolvers

## Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **API Design**: RESTful API with structured route handling
- **File Uploads**: Multer middleware for handling multipart form data
- **Session Management**: Express sessions with PostgreSQL storage using connect-pg-simple

## Authentication System
- **Provider**: Replit Auth with OpenID Connect (OIDC)
- **Session Storage**: PostgreSQL-backed sessions with automatic cleanup
- **Strategy**: Passport.js with OpenID Client strategy
- **Security**: HTTP-only cookies with secure flags and CSRF protection

## Database Layer
- **ORM**: Drizzle ORM with type-safe queries
- **Database**: PostgreSQL via Neon serverless with WebSocket connections
- **Schema**: Structured with users, posts, likes, and sessions tables
- **Migrations**: Managed through Drizzle Kit with version control

## File Storage
- **Strategy**: Local file system storage in uploads directory
- **Processing**: File type validation and size limits (10MB max)
- **Serving**: Static file serving through Express with direct URL access
- **Supported Formats**: Images (JPEG, PNG, GIF) and videos (MP4, MOV, AVI)

## Data Models
- **Users**: Profile information with Replit Auth integration, onboarding completion status, selected interests array, displayName for preferred calling name, and voiceIntroUrl for name pronunciation audio
- **Posts**: Content with file attachments, captions, tags, categories, mandatory onboarding demonstration flag, and subjective purpose explanations
- **Likes**: Many-to-many relationship between users and posts
- **Sessions**: Secure session storage for authentication state

## Key Features
- **Email-First Authentication**: Users must connect with email before accessing any account creation features
- **Voice Name Introduction**: Users record their name during setup; others can click "Hear Name" button on profiles to hear proper pronunciation
- **Four-Step Account Creation**: 1) Email connection, 2) Name & voice recording, 3) Photo capture, 4) Select minimum 4 interests, 5) Create proof content for each interest
- **Personality Showcase Profiles**: Activities displayed as "My Personality & Activities" rather than traditional social feeds
- **Replacement-Only Content**: Users can replace activities but cannot delete them to maintain authentic identity
- **Interest Categories**: Music, Sports, Cooking, Art, Gym, Travel, Dancing, Photography, Gaming, Business (10 total categories)
- **Verified Proof Portfolios**: Portfolio-style profile display featuring verified authentic interest demonstrations with "✓ VERIFIED" badges
- **Subjective Content Requirements**: All posts require detailed explanations of purpose and personal meaning
- **Content Authentication**: Platform requires genuine skill demonstration during account creation - no fake claims allowed
- **Account Access Control**: No access to platform until mandatory proof requirements are completed

# External Dependencies

## Core Framework Dependencies
- **React Ecosystem**: React 18, React DOM, React Query for state management
- **Build Tools**: Vite with TypeScript support and development plugins
- **Routing**: Wouter for lightweight client-side routing

## UI and Styling
- **Component Library**: Radix UI primitives for accessible components
- **Design System**: shadcn/ui components with class-variance-authority
- **Styling**: Tailwind CSS with PostCSS processing
- **Icons**: Lucide React for consistent iconography

## Backend Services
- **Database**: Neon PostgreSQL serverless database
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Authentication**: Replit Auth with OpenID Connect
- **File Uploads**: Multer for multipart form handling

## Development Tools
- **TypeScript**: Full type safety across frontend and backend
- **ESBuild**: Fast bundling for production builds
- **Replit Integration**: Development banner and cartographer plugins
- **Error Handling**: Runtime error overlay for development

## Validation and Forms
- **Schema Validation**: Zod for runtime type checking
- **Form Handling**: React Hook Form with resolver integration
- **File Validation**: Custom middleware for upload restrictions