# Design Guidelines: Digital Library Platform

## Design Approach

**Reference-Based Approach**: Drawing inspiration from Apple Books, Goodreads, and Medium to create an elegant, reading-focused experience that balances book discovery with immersive content consumption.

**Core Principles**:
- Reading-first typography with exceptional legibility
- Clean, spacious layouts that let books and content breathe
- Sophisticated library aesthetic with modern digital polish
- Seamless transition between browsing and reading modes

---

## Typography System

**Primary Font**: Literata or Lora (Google Fonts) - serif for reading content
**Secondary Font**: Inter or Open Sans - sans-serif for UI elements

**Type Scale**:
- Hero Headlines: text-6xl (60px) / font-bold
- Page Titles: text-4xl (36px) / font-bold
- Section Headers: text-2xl (24px) / font-semibold
- Book Titles: text-xl (20px) / font-semibold
- Body Text (Reading): text-lg (18px) / leading-relaxed / font-normal
- UI Labels: text-base (16px) / font-medium
- Metadata: text-sm (14px) / font-normal

---

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 6, 8, 12, and 16 (p-2, m-4, gap-6, py-8, px-12, mb-16)

**Container Widths**:
- Homepage/Catalog: max-w-7xl
- Reading Interface: max-w-3xl (optimal reading width)
- Book Details: max-w-5xl

**Grid Systems**:
- Book Grid: grid-cols-2 md:grid-cols-4 lg:grid-cols-6 (cover display)
- Featured Section: grid-cols-1 md:grid-cols-3 (larger cards)

---

## Component Library

### Navigation
- Fixed top navbar with logo, search bar, and user actions
- Categories dropdown/sidebar with genre filters
- Breadcrumb navigation for nested sections

### Book Catalog Components

**Book Cover Cards**:
- Vertical card with book cover image (aspect-ratio-2/3)
- Title truncated at 2 lines
- Author name below title
- Subtle shadow on hover with slight scale transform
- Optional rating stars and read count

**Featured Book Hero**:
- Full-width section with large book cover on left (30% width)
- Book details, description, and CTA on right (70% width)
- Gradient backdrop behind text for readability
- "Start Reading" and "Add to Library" buttons

**Category Sections**:
- Horizontal scrollable carousels for each genre
- Section title with "See All" link
- 6-8 books visible at once on desktop

### Reading Interface

**Book Reader**:
- Centered text column (max-w-3xl) with generous margins
- Chapter navigation sidebar (collapsible on mobile)
- Top toolbar: progress indicator, font controls, bookmark
- Bottom pagination with chapter prev/next
- Distraction-free mode (hides UI on scroll)
- Reading progress bar at top of viewport

### Upload/Publish Interface

**Book Upload Form**:
- Two-column layout: left for cover upload preview, right for metadata fields
- Fields: Title, Author, Genre(s), Description, PDF/EPUB file upload
- Cover image upload with drag-and-drop zone
- Rich text editor for book description
- Tags/keywords selector
- Privacy settings (Public/Private/Unlisted)

### Search & Filter

**Search Bar**:
- Prominent centered search in hero or sticky header
- Real-time suggestions dropdown
- Advanced filters: genre, author, publication year, rating

**Filter Sidebar**:
- Checkboxes for genres (multi-select)
- Rating filter (star-based)
- Sort options: Popular, Recent, Title, Author

---

## Page Structures

### Homepage
1. **Hero Section**: Featured book of the week with large cover and description (60vh)
2. **Quick Search Bar**: Centered, prominent search with popular genres below
3. **Trending Now**: Horizontal carousel of popular books
4. **New Arrivals**: Grid of recently added books (2x4 grid)
5. **Browse by Genre**: 2-column grid of genre cards with representative imagery
6. **Community Highlights**: Featured reviews or reader statistics
7. **Footer**: Links to upload, about, help, social media

### Catalog/Library Page
- Filter sidebar (25% width, sticky)
- Book grid (75% width, 4-6 columns)
- Pagination at bottom
- Sort dropdown in top-right
- View toggle: Grid vs. List view

### Book Detail Page
- Large book cover (left, 30%)
- Title, author, rating, metadata (right, 70%)
- Action buttons: Read Now, Add to Library, Share
- Tabs: Description, Reviews, Similar Books
- Related books carousel at bottom

### Reader Page
- Full-screen reading interface
- Minimal header with book title and exit button
- Main content area with optimal reading width
- Floating controls for font size, theme, bookmark
- Chapter navigation drawer (slide from left)

---

## Images

**Hero Section**: Use a sophisticated library or reading-themed image - warm lighting, bookshelves, cozy reading nook aesthetic. Should evoke the feeling of discovery and intellectual curiosity.

**Book Covers**: All book cards require cover images (placeholder for user uploads)

**Genre Cards**: Representative imagery for each genre (e.g., fantasy landscape, mystery silhouette, romance sunset)

**Background Treatments**: Subtle paper texture or gradient overlays for section backgrounds

---

## Interactions

- Smooth page transitions between browse and read modes
- Book cover hover: slight lift (scale-105) with shadow
- Search: animated focus state with expanding width
- Reader: fade in/out UI on scroll for distraction-free reading
- Progress indicators: smooth animated fill

**Accessibility**: WCAG AA compliant contrast ratios, keyboard navigation for reader, focus indicators, semantic HTML structure, ARIA labels for icons