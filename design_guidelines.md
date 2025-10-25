# Design Guidelines: Fullscreen Digital Photo Frame

## Design Approach

**Reference-Based Approach**: Drawing inspiration from premium smart displays (Google Nest Hub, Amazon Echo Show) and Apple's Photo screensavers, focusing on creating an ambient, non-intrusive experience that showcases photos beautifully while providing useful information at a glance.

**Core Principle**: Maximize photo visibility while maintaining information legibility through thoughtful overlay design and strategic use of backdrop blur and subtle shadows.

---

## Typography System

**Font Family**: 
- Primary: 'Inter' or 'SF Pro Display' via Google Fonts for clean, modern readability
- Monospace: 'JetBrains Mono' for time display (optional stylistic choice)

**Type Scale**:
- Time Display: text-6xl to text-7xl, font-light (72-96px)
- Event Titles: text-base, font-medium (16px)
- Event Times: text-sm, font-normal (14px)
- Setup Headings: text-4xl, font-bold (36px)
- Setup Body: text-lg, font-normal (18px)
- Notification Header: text-lg, font-semibold
- Notification Body: text-sm, font-normal

---

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 6, and 8 for consistent spacing (p-2, m-4, gap-6, space-y-8)

**Grid Structure**:
- Photo Display: Full viewport (w-screen h-screen)
- Information Overlays: Positioned absolutely with consistent padding (p-6 to p-8)
- Setup Page: Centered container with max-w-2xl

---

## Component Library

### 1. Photo Display
- Full-screen background image with object-cover and object-center
- Smooth crossfade transitions between photos (5-second duration, transition-opacity)
- Preload next image for seamless experience
- No borders, frames, or decorative elements

### 2. Bottom Left Information Panel
**Container**:
- Positioned absolute, bottom-6 to bottom-8, left-6 to left-8
- Semi-transparent backdrop with backdrop-blur-xl and bg-black/40
- Rounded corners (rounded-2xl)
- Padding: p-6
- Subtle shadow for depth (shadow-2xl)

**Time Display**:
- Large, bold display in text-6xl or text-7xl
- Include day of week and date below in text-lg
- Stack vertically with space-y-1

**Calendar Events Section**:
- Positioned directly below time with mt-6 spacing
- Header: "Upcoming Events" in text-sm, uppercase, tracking-wide, opacity-70
- Event list with max of 3-5 upcoming events
- Each event card with py-3, border-b border-white/10 (except last)
- Event structure: Title (font-medium), Time (text-sm, opacity-80), mini time-until indicator

### 3. Top Right Notification Toast
**Container**:
- Positioned absolute, top-6, right-6
- Backdrop-blur-xl with bg-white/90 (light notification for contrast)
- Rounded-xl with shadow-2xl
- Padding: p-4 to p-6
- Animate slide-in from right (transform translate-x)
- Auto-dismiss after 10 seconds with fade-out

**Content Structure**:
- Clock icon or alert indicator (Heroicons: bell icon)
- Event title in font-semibold
- Time remaining display in text-sm
- Small "Dismiss" action in top-right corner

### 4. Setup Flow Page
**Layout**:
- Centered vertically and horizontally (flex items-center justify-center min-h-screen)
- Container: max-w-2xl with p-8
- Light background (bg-gray-50 or bg-white)

**Step Indicator**:
- Horizontal step progress at top
- 3 steps: "Connect Dropbox" → "Select Photos" → "Connect Calendar"
- Active step highlighted, completed steps with checkmarks

**Connection Cards**:
- Each service (Dropbox, Google Calendar) as a card
- Grid layout for side-by-side presentation (grid-cols-1 md:grid-cols-2 gap-6)
- Card structure: Icon, Service name, Description, "Connect" button
- Cards with border, rounded-xl, p-6, hover state with subtle shadow growth

**Folder Selection**:
- Dropdown or tree view for Dropbox folder structure
- Preview thumbnails of 3-4 sample photos from selected folder
- Grid display (grid-cols-3 gap-2) for thumbnails

**Action Buttons**:
- Primary: Large, prominent "Continue" or "Start Photo Frame" button
- Full width on mobile, auto width on desktop
- Positioned at bottom of each step

### 5. Photo Slideshow Controls (Subtle, Hidden by Default)
- Bottom center position
- Appear on mouse movement, fade after 3 seconds of inactivity
- Minimal controls: Previous, Pause/Play, Next icons
- Semi-transparent backdrop similar to info panel
- Small icon buttons with rounded-full design

---

## Accessibility Considerations

- All overlay text must have sufficient contrast against photo backgrounds
- Consistent use of backdrop-blur and semi-transparent backgrounds ensures readability
- Focus states for all interactive elements in setup flow
- Keyboard navigation support (arrow keys for photo navigation, Escape to access settings)
- ARIA labels for icon-only buttons
- Respect system-level motion preferences for transitions

---

## Interaction Patterns

**Photo Transitions**:
- 30-second default display time per photo
- Crossfade opacity transition (duration-[5000ms])
- Random order with smart shuffling (avoid immediate repeats)

**Info Panel Behavior**:
- Always visible with semi-transparent treatment
- Slight opacity increase on hover (hover:bg-black/50)
- Calendar events auto-update every 5 minutes

**Notification System**:
- Slide in from top-right with spring animation
- Display for 10 seconds, then fade out
- Stack multiple notifications if needed (max 2 visible)
- Only show notifications between 7 AM - 10 PM (configurable)

**Setup Flow**:
- Linear progression through steps
- "Skip Calendar" option for users who only want photos
- Preview mode after setup showing sample layout

---

## Images

**Hero/Main Content**: The entire application IS the photo display - fullscreen Dropbox images serve as the constantly-changing hero background.

**Setup Page**: 
- Dropbox logo icon for connection card
- Google Calendar logo icon for calendar connection card
- Thumbnail previews (200x200px) in 3-column grid showing sample photos from selected folder
- Success checkmark illustrations for completed steps

**No static hero image needed** - the dynamic photo slideshow is the primary visual element.