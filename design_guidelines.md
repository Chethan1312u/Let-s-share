# Design Guidelines: Music Sharing + Movie Recommendation Platform

## Design Approach

**Reference-Based Strategy**: Drawing inspiration from YouTube's content-first grid layouts, Spotify's clean media interfaces, and Letterboxd's discovery patterns, enhanced with vibrant gradients and dynamic animations. This platform prioritizes visual content discovery with energetic, playful interactions.

**Core Principles**:
- Media-first: Thumbnails and visual content dominate the interface
- Dynamic colors: Multi-color palette with gradients for visual variety
- Fluid motion: Smooth animations and transitions throughout
- Varied layouts: Mixed card styles and grid patterns for visual interest
- Quick actions: Prominent like, share, and report controls

---

## Typography

**Font Stack**: 
- Primary: Inter (via Google Fonts) - clean, modern sans-serif for UI elements and body text
- Display: Space Grotesk (via Google Fonts) - distinctive for headings and emphasis

**Hierarchy**:
- Page titles: text-4xl font-bold (Space Grotesk)
- Section headers: text-2xl font-semibold (Space Grotesk)
- Card titles: text-lg font-medium (Inter)
- Body text: text-base (Inter)
- Metadata/captions: text-sm text-muted (Inter)
- Buttons: text-sm font-medium (Inter)

---

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 6, 8, 12, 16, and 24 (e.g., p-4, m-8, gap-6, space-y-12)

**Container Strategy**:
- Max width: max-w-7xl for main content areas
- Page padding: px-4 md:px-8 lg:px-12
- Section spacing: py-12 md:py-16 lg:py-24

**Grid Patterns**:
- Media grids: grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-4 md:gap-6
- Dashboard: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6
- Recommendations: grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6 gap-3

---

## Component Library

### Navigation
**Top Navbar**: Fixed header with logo, search bar (centered, prominent), user profile, and "Share Link" CTA button. Use backdrop-blur-md for glassmorphism effect when scrolling over content.

**Tab Navigation**: For filtering Music/Movies on home and dashboard pages. Use border-b-2 active state indicator.

### Home Page
**Hero Section**: 60vh height with gradient overlay, centered search bar (w-full max-w-2xl), tagline above (text-5xl font-bold tracking-tight), and "Start Sharing" CTA below. Feature a dynamic collage of popular thumbnails as the background.

**Trending Section**: Horizontal scrollable carousel (snap-x) showing top 10 links with large thumbnails (aspect-video), title overlay on hover, play icon centered.

**Discovery Feed**: Infinite scroll masonry-style grid of link cards. Each card shows thumbnail (aspect-video or aspect-square for music), title (line-clamp-2), creator name, view count, and quick like button.

### Link Cards
Standard card component used throughout:
- Thumbnail container with aspect-video ratio
- Play button overlay (absolute center) appearing on hover
- Duration badge (absolute bottom-right, px-2 py-1 rounded text-xs)
- Title and metadata below thumbnail (p-3)
- Source platform icon (YouTube/Spotify/Vimeo) as badge
- Like count with heart icon

### Player Page (/play/[id])
**Layout**: Two-column on desktop (lg:grid-cols-[1fr_400px]), single column on mobile

**Left Column**:
- Embedded player (aspect-video, w-full, rounded-lg overflow-hidden)
- Title below (text-3xl font-bold pt-6)
- Creator info row (flex items-center justify-between) with avatar, username, upload date
- Action buttons row (flex gap-4 pt-4): Like (with count), Share dropdown, Report button
- Description section (pt-8, prose max-w-none)

**Right Column (Sidebar)**:
- "More Like This" section with vertical list of 8-10 recommendation cards (smaller thumbnails, aspect-video w-full, title text-sm, compact spacing gap-3)
- Each recommendation card clickable as a whole unit

### Share Form Page (/share)
**Centered card layout** (max-w-2xl mx-auto):
- Page title centered (text-3xl font-bold pb-8)
- Large URL input field (h-14 text-lg) with paste icon
- Auto-detected type badge appears when URL is valid
- Preview card shows extracted thumbnail and metadata before submission
- Category selector (Music/Movie) as large button toggle
- Submit button full-width (h-12)

### Dashboard (/dashboard)
**Header section**: User stats (Total Links, Total Likes, Views) as cards in grid-cols-3 layout

**Tabs**: "All Links", "Music", "Movies" for filtering

**Grid**: User's links displayed in grid with edit/delete icons on hover overlay. Empty state with illustration and "Share Your First Link" CTA when no content.

### Search & Filters
**Search bar**: Prominent in navbar, expands to full width on mobile focus. Dropdown suggestions appear below with thumbnail previews.

**Filter bar**: Sticky below navbar with pill-style chips for Type (All/Music/Movies), Sort (Trending/Newest/Most Liked), platform filters (YouTube/Spotify/Vimeo).

### Modals
**Report Modal**: Centered card (max-w-md) with radio button options for report reasons, textarea for details, and action buttons (Cancel/Submit).

### Authentication
**Login/Signup forms**: Centered card (max-w-md), split with "Continue with Google" button (with Google icon), divider with "or", then email/password fields. Toggle between login/signup modes.

---

## Images

**Hero Background**: Dynamic collage mosaic composed of 20-30 popular music/movie thumbnails in a scattered, slightly overlapping pattern with gradient overlay (from transparent to solid at bottom). Creates visual energy and immediately communicates the platform's content.

**Empty States**: Illustration-style graphics for:
- Dashboard with no links: Person holding musical notes/film reel
- No search results: Magnifying glass with music notes
- No recommendations: Popcorn and headphones icons

**Thumbnails**: All link cards use fetched thumbnails from oEmbed. Maintain consistent aspect-video ratio. Use skeleton loaders (animate-pulse) during loading.

**User Avatars**: Small circular avatars (h-8 w-8 md:h-10 md:w-10) next to usernames. Default to initials in rounded background if no profile picture.

---

## Color Palette

**Primary Brand Colors** (for variety):
- Purple: Primary brand color for main CTAs and music content
- Blue: Secondary accent for informational elements
- Pink: Tertiary accent for likes and favorites
- Orange: Quaternary accent for trending and hot content

**Usage Strategy**:
- Music cards: Purple/pink gradient accents
- Movie cards: Blue/purple gradient accents
- Trending items: Orange accent borders/badges
- Liked items: Pink heart icons and borders
- Platform badges: Color-coded (YouTube=red, Spotify=green, Vimeo=blue)

**Color Distribution**: Vary accent colors across cards in grids for visual variety. Use nth-child patterns or random color assignment for dynamic feel.

---

## Animation & Motion

**Transition System**:
- Fast interactions (150ms): Button presses, checkbox toggles
- Medium interactions (250ms): Card hovers, menu open/close
- Slow interactions (400ms): Page transitions, modal fade-ins

**Hover Effects**:
- Cards: `hover:scale-105 hover:shadow-xl transition-all duration-300`
- Buttons: Built-in elevation, add `group` for child animations
- Images: `hover:brightness-110 transition-all duration-250`
- Icons: `hover:rotate-12 transition-transform`

**Entrance Animations**:
- Fade in + slide up for page sections: `animate-in fade-in slide-in-from-bottom-4 duration-500`
- Staggered grid items: Use CSS animation-delay with nth-child
- Modal entrances: Scale + fade `animate-in zoom-in-95 fade-in duration-300`

**Micro-interactions**:
- Like button: Heart scale bounce on click
- Share button: Copy icon check animation
- Loading states: Pulse animations for skeletons
- Success toasts: Slide in from top-right

---

## Interaction Patterns

**Cards**: 
- Default: `transition-all duration-300 hover:scale-105 hover:shadow-2xl hover:-translate-y-1`
- Add gradient border on hover: `hover:border-gradient-to-r`
- Play button scales up: `group-hover:scale-110`

**Buttons**: 
- Shadow elevation increases on hover (built-in)
- Add ripple effect on click (optional)
- Loading state shows spinner

**Links**: 
- Underline decoration on hover with color transition
- External links show icon with rotate animation

**Loading**: 
- Skeleton screens with shimmer animation
- Spinner with smooth rotation
- Progress bars for uploads

**Infinite Scroll**: 
- Load more trigger at 80% with fade-in animation
- New items slide in from bottom

**Gestures**:
- Swipe cards on mobile for actions
- Pull to refresh on feed pages
- Long-press for context menus