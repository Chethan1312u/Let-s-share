# Music Sharing + Movie Recommendation Platform

## Overview

A full-stack web platform for sharing and discovering music and movies through external links (YouTube, Spotify, Vimeo). Users can submit content URLs, stream them inline, discover recommendations, and engage with the community through likes, comments with emoji support, and reports. The platform features user profiles with customizable nicknames and removable profile photos, creator attribution on all content, and personalized movie recommendations via TMDB API.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React 18 with Vite as the build tool and development server. The application uses a client-side routing approach with wouter for lightweight navigation.

**UI Framework**: shadcn/ui components built on Radix UI primitives with Tailwind CSS for styling. The design system follows the "new-york" style variant with custom color tokens and spacing primitives defined in CSS variables.

**State Management**: TanStack Query (React Query) for server state management with custom query client configuration. Local component state managed via React hooks.

**Design System**: 
- Typography: Inter for UI/body text, Space Grotesk for headings
- Layout: Responsive grid patterns with breakpoint-based columns
- Component patterns: Media-first cards, gradient overlays, elevation-based hover states
- Color system: Dynamic multi-color semantic palette with HSL tokens
  - Purple (primary): Music content and primary actions
  - Blue: Movie content and informational elements
  - Pink: Likes and favorites
  - Orange: Trending and hot content
- Animations: Staggered entrance animations with accessibility guards (prefers-reduced-motion)
- Visual treatments: Subtle gradient overlays (10% opacity) for content type distinction

**Key Design Patterns**:
- Composition over configuration for reusable components
- Custom hooks for authentication (`useAuth`) and shared logic
- Route-based code organization with page components in `/pages`
- Centralized API request handling through `apiRequest` utility

### Backend Architecture

**Runtime**: Node.js with Express.js server framework running in ESM module mode.

**API Design**: RESTful HTTP endpoints under `/api` namespace following resource-oriented patterns:
- `/api/auth/*` - Authentication endpoints (login, signup, logout, forgot-password, reset-password)
- `/api/auth/profile` - Update user profile (nickname, profile image, remove photo)
  - PATCH with `{ nickname: string }` to update display name
  - PATCH with `{ removeProfileImage: true }` to remove profile photo
- `/api/users/:userId` - Get public user profile
- `/api/users/:userId/links` - Get user's shared content
- `/api/links` - CRUD operations for shared content (returns creator attribution data)
- `/api/links/:id` - Get single link with creator information
- `/api/links/:id/like` - Like toggle endpoint
- `/api/links/:id/comments` - Get/post comments for a link
- `/api/comments/:id` - Delete comment (requires auth, user must own comment)
- `/api/links/:id/recommendations` - Movie recommendations
- `/api/search` - Full-text search with creator attribution

**Authentication**: Dual authentication system supporting both Replit Auth (OIDC) and email/password login:
- **Replit Auth**: OpenID Connect integration via Passport.js strategy for users with Replit/Google/GitHub accounts
- **Email/Password**: Local authentication via Passport Local Strategy with bcrypt password hashing for users without Replit accounts
- Both methods share the same session management system
- Session format: `{ claims: { sub: userId }, expires_at?, refresh_token? }`
- OIDC users have token expiration and refresh logic; local users have simple session validation

**Password Reset**: Secure token-based password reset for email/password accounts:
- Accessible via "Forgot your password?" link in login dialog
- Generates cryptographically secure random token (32 bytes hex)
- Tokens expire after 1 hour and are single-use only
- Email integration: Uses Resend API (3,000 emails/month free)
- Fallback: Reset links logged to server console when email fails
- Security: Never exposes tokens in API responses, prevents email enumeration

**Session Strategy**: 
- Server-side sessions stored in database
- 7-day session TTL
- HTTP-only, secure cookies
- CSRF protection through session secret
- isAuthenticated middleware branches on `expires_at` presence to support both auth types

**Metadata Extraction**: Server-side service layer (`lib/metadata.ts`) that:
- Validates supported platforms (YouTube, Spotify, Vimeo)
- Fetches oEmbed/noembed data for title, thumbnail, duration
- Provides fallback metadata when API calls fail
- Generates embed URLs for iframe streaming

**External API Integration**:
- TMDB API for movie recommendations and search
- Graceful degradation when API keys are missing
- Rate limiting considerations for third-party services

### Database Architecture

**ORM**: Drizzle ORM with Neon serverless PostgreSQL driver using WebSocket connections.

**Schema Design**:
- `users` - User profiles (id, email, firstName, lastName, nickname, profileImageUrl, passwordHash)
  - nickname: optional customizable display name
  - passwordHash: nullable varchar for email/password users (bcrypt hashed)
  - Replit Auth users have null passwordHash
- `sessions` - Express session storage (required for both auth methods)
- `links` - Shared content (id, userId, type, url, title, thumbnail, platform, metadata)
- `likes` - Many-to-many relationship between users and links
- `comments` - User comments on links (id, userId, linkId, content, createdAt)
  - Supports emoji and text content
  - Foreign keys with cascade delete
  - Indexed on linkId for efficient retrieval
- `reports` - Content moderation flags (userId, linkId, reason, status)
- `password_reset_tokens` - Secure password reset tokens (id, userId, token, expiresAt, used, createdAt)

**Data Relationships**:
- Users → Links: One-to-many (cascade delete)
- Users → Likes: Many-to-many via junction table
- Users → Comments: One-to-many (cascade delete)
- Links → Comments: One-to-many (cascade delete)
- Users → Reports: One-to-many
- Links → Reports: One-to-many

**Storage Layer Pattern**: Abstraction interface (`IStorage`) in `server/storage.ts` providing:
- Type-safe database operations
- Complex queries with joins for like counts and user preferences
- Creator attribution via JOIN queries (`getAllLinksWithCreator`, `getLinkWithCreator`)
- Filtering, sorting, and pagination support
- Transaction safety through Drizzle's query builder

**Creator Attribution System**: 
- `LinkCreatorSummary` type: Server-computed fields (displayName, initials, profileImageUrl) prevent email exposure
- `getDisplayName()` utility: Cascading fallback (nickname → firstName+lastName → email)
- `getInitials()` utility: Generates 2-character initials from user data
- Security: All creator data computation happens server-side before API responses
- JOIN queries: Efficient single-query fetch of links with creator information

### Build & Deployment

**Development**: 
- Vite dev server with HMR
- tsx for TypeScript execution without compilation
- Concurrent frontend/backend development on single port

**Production Build**:
- Vite bundles frontend to `dist/public`
- esbuild bundles server to `dist/index.js` (ESM format)
- Static file serving from Express in production mode

**Type Safety**: 
- Shared TypeScript types in `/shared` directory
- Zod schemas for runtime validation
- Path aliases for clean imports (@/, @shared/, @assets/)

## External Dependencies

### Third-Party Services

**Replit Auth (OpenID Connect)**: One of two authentication options using `openid-client` and Passport.js OIDC strategy. Handles OAuth flow, JWT tokens, token refresh, and user profile management for users with Replit/Google/GitHub accounts.

**Email/Password Authentication**: Alternative authentication method using Passport Local Strategy and bcrypt for users without Replit accounts:
- Password hashing with bcrypt (10 salt rounds)
- Signup endpoint: POST /api/auth/signup
- Login endpoint: POST /api/auth/login-local  
- All user API responses sanitized to strip passwordHash for security

**TMDB API**: Movie recommendation engine requiring `TMDB_API_KEY` environment variable. Provides:
- Movie recommendations by ID
- Genre-based fallback suggestions  
- Movie search functionality

**oEmbed/noembed APIs**: Metadata extraction services for supported platforms:
- YouTube oEmbed endpoint
- Vimeo oEmbed endpoint
- noembed.com as fallback for Spotify

### Database

**Neon Serverless PostgreSQL**: Production database requiring `DATABASE_URL` environment variable. Uses WebSocket protocol via `@neondatabase/serverless` driver for serverless compatibility.

### UI Component Libraries

**Radix UI**: Headless component primitives (accordion, dialog, dropdown, popover, etc.) providing accessibility and keyboard navigation.

**React Icons**: Icon library (react-icons) for platform logos (YouTube, Spotify, Vimeo) and UI icons via Lucide React.

### Development Tools

**Replit-specific plugins**:
- `@replit/vite-plugin-runtime-error-modal` - Error overlay
- `@replit/vite-plugin-cartographer` - Development tooling
- `@replit/vite-plugin-dev-banner` - Development environment indicator

### Environment Variables Required

- `DATABASE_URL` - PostgreSQL connection string
- `SESSION_SECRET` - Express session encryption key
- `REPL_ID` - Replit workspace identifier (auto-provided)
- `ISSUER_URL` - OIDC provider URL (defaults to replit.com/oidc)
- `TMDB_API_KEY` - Optional, for movie recommendations
- `RESEND_API_KEY` - Optional, for sending password reset emails via Resend
- `FROM_EMAIL` - Optional, email address to send from (defaults to onboarding@resend.dev)