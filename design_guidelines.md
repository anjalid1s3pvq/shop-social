# Design Guidelines: Shopping Community Platform

## Design Approach: Reference-Based (Social Commerce Hybrid)

**Primary Inspirations:**
- **Pinterest**: Visual discovery grid, interest-based organization, masonry layouts
- **Discord**: Community spaces, chat interfaces, active user presence
- **Instagram Shopping**: Product cards, social engagement patterns
- **Airbnb**: Trust elements, user profiles, community feel

**Core Principle**: Blend vibrant social engagement with clean shopping discovery, creating an inviting space where product enthusiasm meets community connection.

---

## Typography System

**Font Stack**: 
- Primary: Inter (Google Fonts) - clean, modern, excellent readability
- Accent: Outfit (Google Fonts) - friendly, rounded for headings

**Hierarchy**:
- Hero Headlines: text-5xl md:text-6xl lg:text-7xl, font-bold
- Section Headers: text-3xl md:text-4xl, font-bold
- Card Titles: text-xl font-semibold
- Body Text: text-base leading-relaxed
- Small Text/Metadata: text-sm text-gray-600

---

## Layout System

**Spacing Primitives**: Tailwind units of 2, 4, 6, 8, 12, 16, 20, 24
- Component padding: p-4, p-6, p-8
- Section spacing: py-16 md:py-20 lg:py-24
- Card gaps: gap-4, gap-6, gap-8

**Container Strategy**:
- Full-width sections with max-w-7xl inner containers
- Content areas: max-w-6xl
- Chat/messaging: max-w-4xl
- Text-heavy content: max-w-prose

**Grid Layouts**:
- Interest cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-4
- User discovery: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Product shares: Pinterest-style masonry grid
- Featured groups: grid-cols-1 lg:grid-cols-2

---

## Component Library

### Navigation
- Fixed top navbar with glass-morphism effect (backdrop-blur-lg)
- Logo left, main nav center, user profile/notifications right
- Search bar integrated prominently
- Mobile: Hamburger menu with slide-out drawer

### Hero Section
- Full-width hero (h-[600px] md:h-[700px])
- Large lifestyle image showing diverse shoppers connecting
- Centered content overlay with blurred background containers for text/CTA
- Primary CTA: "Join the Community" + Secondary: "Explore Interests"
- Trust badge: "50,000+ Active Shoppers" with icon

### Interest/Category Cards
- Rounded-2xl cards with hover lift effect (transform transition)
- Category icon at top, bold title, member count
- Subtle gradient background per category
- Grid layout with consistent aspect ratios

### User Profile Cards
- Avatar (rounded-full, 64px on desktop)
- Username, interests tags (pill-shaped badges)
- "Connect" button, mutual interests indicator
- Compact design optimized for grid display

### Chat Interface Components
- **Live Support Widget**: Fixed bottom-right, circular trigger button with pulsing indicator
- **Chat Window**: Rounded-2xl overlay (400px wide, 600px tall), message bubbles with timestamps
- **Group Chat Rooms**: Sidebar channel list + main message area layout (Discord-inspired)
- **Message Bubbles**: Rounded corners, sender alignment (left/right), metadata below

### Product Share Cards
- Image-first design with rounded corners
- Product title overlay on hover
- Sharer profile mini-badge
- Save/like interaction buttons
- Masonry grid prevents uniform heights (Pinterest-style)

### Community Groups Section
- Large feature cards (2-column on desktop)
- Group cover image, member avatars cluster, description preview
- "Join Group" CTA, activity indicators (recent posts count)

### Discovery Feed
- Infinite scroll layout
- Mixed content: product shares, discussion posts, new members
- Filter chips at top (All, Fashion, Tech, Home, etc.)
- Sticky filter bar on scroll

### Footer
- 4-column layout on desktop (About, Popular Interests, Resources, Connect)
- Newsletter signup with inline form
- Social media links, trust badges
- Live support availability indicator

---

## Animations

**Minimal, purposeful only:**
- Card hover: slight scale (scale-105) + shadow increase
- Chat messages: slide-in fade for new messages
- Loading states: subtle skeleton screens
- Page transitions: none (instant navigation)

---

## Images

**Hero Section**: 
- Large, vibrant lifestyle image showing diverse group of people shopping together/sharing finds on devices
- Bright, energetic mood with natural lighting
- Should convey community, discovery, excitement
- Dimensions: 1920x1080, high quality

**Category Cards**: 
- Icon-based representations (use Heroicons)
- Subtle gradient backgrounds instead of photos

**User Profiles**: 
- Circular avatars throughout (use placeholder service initially)

**Product Shares**: 
- Mixed product photography in feed
- User-generated content aesthetic
- Variable aspect ratios for masonry grid

**Group Covers**: 
- Wide banner images representing group themes
- 16:9 ratio, moderate height (200-300px)

---

## Accessibility

- Consistent focus states with visible outlines
- ARIA labels for all interactive elements
- Keyboard navigation for chat interfaces
- Color contrast ratios meet WCAG AA standards
- Form inputs with clear labels and error states
- Screen reader friendly chat notifications