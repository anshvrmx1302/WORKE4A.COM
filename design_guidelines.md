# WorkE4a Design Guidelines

## Design Approach

**Reference-Based Approach**: Drawing inspiration from leading platforms in the freelancing and learning space including Upwork (marketplace trust and professionalism), Udemy (course presentation), and Linear (modern dashboard aesthetics). The design emphasizes credibility, visual hierarchy, and seamless task flows across complex user journeys.

**Key Principles**: 
- Trust-first design with clear visual hierarchies
- Information density balanced with breathing room
- Professional yet approachable aesthetic
- Seamless role-switching experience

---

## Typography System

**Primary Font**: Inter (Google Fonts) - Clean, professional, excellent for interfaces
**Secondary Font**: Outfit (Google Fonts) - Modern, friendly for headings and course titles

**Hierarchy**:
- **Hero Headlines**: Outfit, 4xl-6xl (responsive), font-bold
- **Section Headers**: Outfit, 2xl-3xl, font-semibold
- **Card Titles**: Inter, lg-xl, font-semibold
- **Body Text**: Inter, base, font-normal, leading-relaxed
- **Metadata/Labels**: Inter, sm, font-medium, uppercase tracking-wide for emphasis
- **Captions**: Inter, xs-sm, font-normal

---

## Layout System

**Spacing Primitives**: Tailwind units of 2, 4, 6, 8, 12, 16 for consistent rhythm
- **Tight spacing**: p-2, gap-2 (within cards, between icon+text)
- **Standard spacing**: p-4, gap-4 (card padding, form fields)
- **Section padding**: py-12 to py-20 (responsive sections)
- **Container widths**: max-w-7xl for dashboards, max-w-6xl for content, max-w-4xl for forms

**Grid Strategy**:
- Project cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Course catalog: grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4
- Dashboard widgets: grid-cols-1 lg:grid-cols-3 (2:1 split for main content + sidebar)
- Bid/proposal lists: Single column with max-w-4xl for readability

---

## Component Library

### Navigation
**Main Header**: Fixed top, backdrop-blur, border-bottom
- Logo left, primary nav center (Browse Projects, Courses, Dashboard)
- User menu + language switcher + notifications right
- Role indicator badge (Freelancer/Client mode)
- Mobile: Hamburger menu with slide-in drawer

**Freelancer/Client Toggle**: Prominent pill switch in header when user has both roles

### Hero Sections
**Homepage Hero**: Full-width, 80vh minimum
- Split layout: Engaging hero image (right 50%) showing diverse freelancers collaborating or working
- Left: Headline + subheadline + dual CTA (Start Freelancing / Post a Project)
- Search bar with filters (skills, budget range, project type)
- Trust indicators below: "10,000+ Active Freelancers" | "5,000+ Projects Completed"

**Dashboard Hero**: Reduced height (30vh), personalized greeting
- User avatar + "Welcome back, [Name]"
- Quick stats row (Active Bids, Messages, Earnings)
- Background: Subtle gradient or abstract pattern

### Cards & Listings

**Project Card**: 
- Thumbnail/category icon top
- Project title (font-semibold, text-lg)
- Client name + verification badge
- Budget range (prominent, text-xl)
- Skills tags (pill badges with icons)
- Posted date + bid count
- "Submit Proposal" CTA button

**Course Card**:
- Course cover image (16:9 aspect ratio)
- Category badge overlay (top-left)
- Title + instructor name
- Rating stars + student count
- Price (prominent) + "Enroll Now" button
- Progress bar for enrolled students

**Proposal/Bid Card**:
- Freelancer avatar + name + rating
- Proposal excerpt (3-4 lines with "Read more")
- Delivery time + budget
- Skills match indicator (e.g., "8/10 skills match")
- Action buttons (Accept/Decline for clients, Edit for freelancers)

### Forms & Inputs
**Project Brief Form**: Multi-step wizard with progress indicator
- Step 1: Title + Description (rich text editor)
- Step 2: Budget, Timeline, Skills Required
- Step 3: Attachments + Additional Requirements
- Each step: Clear labels above inputs, help text below, validation inline

**AI Proposal Generator**: 
- Dedicated modal with 2-column layout
- Left: Input fields (project context, your experience)
- Right: Live preview of generated proposal
- "Generate Proposal" button with loading state
- Edit tools (regenerate sections, adjust tone slider)

**Course Creator**:
- Section-based builder with drag-to-reorder
- Module cards with collapse/expand
- Lesson editor with video upload, text editor, quiz builder
- Pricing settings with preview

### Dashboards

**Freelancer Dashboard**:
- Top: Earnings widget (large) + Active Projects + Profile Views
- Middle: Recent Bids table with status
- Bottom: Recommended Projects grid + Course Earnings chart

**Client Dashboard**:
- Top: Active Projects overview with status cards
- Middle: Recent Proposals for review
- Bottom: Budget tracking + Hiring analytics

**Course Instructor Dashboard**:
- Revenue chart (line graph, past 30 days)
- Student enrollments table
- Course performance metrics (completion rate, ratings)

### Marketplace Views

**Browse Projects Page**:
- Left sidebar (25%): Filters (Category, Budget, Skills, Posted Date) with sticky positioning
- Right content (75%): Search bar + sort dropdown + project cards grid
- Load more with infinite scroll

**Course Catalog**:
- Hero with featured courses carousel
- Category pills for quick filtering
- Grid layout with course cards
- Filter bar: Category, Price Range, Rating, Level

### User Profiles
- Cover photo (banner-style, 6:1 ratio)
- Avatar overlapping cover (left aligned)
- Bio section + skills tags
- Tabs: Portfolio, Reviews, Courses (if instructor)
- Portfolio: Masonry grid for project showcases

### Payment & Transaction Screens
- Security deposit flow: Step indicator + amount input + escrow explanation + payment method selector
- Withdrawal interface: Balance display (large) + minimum withdrawal threshold + payout methods + transaction history

### Modals & Overlays
- AI Proposal Generator: Full-screen overlay on mobile, centered modal (max-w-4xl) on desktop
- Bid submission: Standard modal with form
- Course preview: Video player modal with course outline sidebar

---

## Icons
**Library**: Heroicons (via CDN)
- Navigation: outline style
- Actions: solid style for primary, outline for secondary
- Status indicators: solid with conditional rendering

---

## Images
**Hero Images Required**:
- Homepage: Professional, diverse team collaboration (technology workspace, multiple people, modern setting)
- Course catalog: Student learning scenario or knowledge/growth concept
- Freelancer success stories: Real or authentic-looking portraits

**Placement Strategy**:
- Homepage hero: Right 50%, object-cover, min-height 80vh
- Course cards: Top, 16:9 aspect ratio, rounded-t-lg
- Project thumbnails: Category-based illustrations or client brand logos
- User avatars: Circular, consistent sizes (sm: 8, md: 12, lg: 16)

---

## Multi-Language Support
**Implementation**:
- Language switcher in header (flag icons + dropdown)
- Text direction handling (LTR/RTL support)
- Dynamic font loading for non-Latin scripts
- All UI strings externalized (no hardcoded text)
- Number/currency formatting per locale

---

## Accessibility & Interactions
- Focus states: Ring with offset on all interactive elements
- Loading states: Skeleton screens for cards, spinners for buttons
- Empty states: Illustration + helpful message + CTA
- Error states: Inline validation with icon + descriptive text
- Success feedback: Toast notifications (top-right, auto-dismiss)
- No hover-dependent functionality (mobile-first)
- Keyboard navigation support throughout