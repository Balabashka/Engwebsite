# Wild - Literary Analysis Portfolio

A modern, responsive Astro website showcasing a comprehensive literary analysis of Cheryl Strayed's "Wild: From Lost to Found on the Pacific Crest Trail" using four different literary theories.

## Features

- ✨ **Responsive Design** - Mobile-first approach with beautiful layouts on all screen sizes
- 🎨 **Dark Wilderness Aesthetic** - Forest green, warm brown, beige, and orange color scheme
- 🧭 **Navigation** - Sticky navbar with dropdown blog menu and mobile hamburger navigation
- 📱 **Mobile Optimized** - Hamburger menu for mobile, smooth interactions
- ⚡ **Smooth Animations** - Scroll progress bar, fade-in animations, and hover effects
- 📚 **Blog Posts** - Four detailed blog posts analyzing Wild through different literary theories
- 🗺️ **Concept Map** - Interactive visual representation of major themes
- 📖 **About Page** - Comprehensive information about Cheryl Strayed and her works

## Project Structure

```
src/
├── pages/
│   ├── index.astro           # Home page with hero, themes, and blog preview
│   ├── about.astro           # About Cheryl Strayed
│   ├── concept-map.astro     # Concept map visualization
│   └── blogs/
│       ├── which-theory.astro         # Which Literary Theory Best Reveals on "Wild"
│       ├── archetypal-theory.astro    # Archetypal Literary Theory
│       ├── feminist-theory.astro      # Feminist Literary Theory
│       └── theory-reflection.astro    # Postcolonial Literary Theory
├── layouts/
│   └── Layout.astro          # Base layout with navbar and footer
├── components/
│   ├── Navbar.astro          # Sticky navigation with dropdown
│   ├── Footer.astro          # Footer with links
│   ├── Hero.astro            # Hero section for home page
│   ├── BlogCard.astro        # Card component for blog previews
│   ├── ThemeCard.astro       # Card component for themes
│   └── ConceptMap.astro      # Interactive concept map component
└── styles/
    └── global.css            # Global styles, variables, and animations

public/
└── images/
    ├── author-placeholder.jpg     # Cheryl Strayed placeholder image
    ├── concept-map.png            # Concept map diagram
    └── trail-placeholder.jpg      # Trail/nature placeholder image
```

## Color Scheme

- **Forest Green**: `#1b4332` - Primary dark color
- **Dark Green**: `#0f2818` - Background
- **Warm Brown**: `#5a3a28` - Accent
- **Beige/Cream**: `#e8d5c4` - Primary text
- **Orange**: `#d97706` - Highlights and buttons
- **Light Orange**: `#f97316` - Hover states

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Navigate to the project directory:
```bash
cd Engwebsite
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The site will be available at `http://localhost:3000`

### Building for Production

```bash
npm run build
```

To preview the production build:
```bash
npm run preview
```

## Pages Overview

### Home Page (`/`)
- Eye-catching hero section with thesis statement
- "How I Plan to Explore This Book" section
- Major themes displayed as interactive cards
- Blog posts preview with descriptions and reading times

### About Page (`/about`)
- Biography of Cheryl Strayed
- Education and career information
- Summary of her published books
- Writing style analysis
- Interesting facts
- Why she's important to literature

### Concept Map Page (`/concept-map`)
- Explanation of what concept maps are
- Interactive visual concept map showing:
  - Grief & Loss
  - Self-Discovery
  - Nature & Survival
  - Healing
  - Human Mistakes
- Detailed explanations of how themes interconnect

### Blog Posts

#### 1. Which Literary Theory Best Reveals on "Wild"
- Personal reaction to the first part of Wild
- Connection to personal experiences (changing majors, overcoming fear)
- Discussion of key quotes and emotional responses
- Analysis of how personal experiences shape reading

#### 2. Archetypal Literary Theory
- How Cheryl's hike follows a rebirth pattern
- Isolation and solitude as archetypal features
- Wilderness as an archetypal symbol
- Portfolio planning section
- Overview of how the analysis will be presented

#### 3. Feminist Literary Theory
- How gender shapes Cheryl's journey
- "Queen of the PCT" nickname and gender expectations
- Confronting gender-based disrespect
- Women's independence and strength
- Challenging societal doubts

#### 4. Postcolonial Literary Theory
- Exploration and colonial ideas
- Tension between personal healing and Indigenous history
- Questions about whose stories are centered
- Critique of Western-centered narratives
- Reflection on all four theories

## Design Features

### Navigation
- **Sticky Navbar**: Always accessible at the top
- **Dropdown Menu**: Blogs section with all four posts
- **Mobile Menu**: Hamburger icon on mobile devices
- **Smooth Interactions**: Hover effects and active states

### Components
- **Cards**: Blog and theme cards with hover animations
- **Hero Section**: Large, eye-catching introduction
- **Concept Map**: Visual representation of interconnected themes
- **Sidebar**: Related posts and key quotes on blog pages

### Typography & Spacing
- Clear hierarchy with semantic HTML headings
- Readable font sizes (1rem base, scaling responsively)
- Generous line-height for readability (1.6-1.9)
- Consistent spacing using CSS variables

### Animations
- Fade-in animations on page load
- Slide transitions on navigation
- Scroll progress bar at top of page
- Hover effects on interactive elements
- Smooth transitions on all state changes

## Customization

### Colors
Edit the CSS variables in `src/styles/global.css`:
```css
:root {
  --color-forest-green: #1b4332;
  --color-orange-accent: #d97706;
  /* ... more colors ... */
}
```

### Content
- Update blog posts by editing the `.astro` files in `src/pages/blogs/`
- Modify the concept map data in `src/components/ConceptMap.astro`
- Change About page content in `src/pages/about.astro`
- Update metadata in `Layout.astro`

### Images
Replace placeholder images in `public/images/` with your own:
- `author-placeholder.jpg` - Portrait of Cheryl Strayed
- `concept-map.png` - Concept map diagram
- `trail-placeholder.jpg` - Pacific Crest Trail imagery

## Performance

- Static site generation for fast loading
- Minimal JavaScript (only for interactive features)
- Optimized CSS with minimal dependencies
- Mobile-first responsive design

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

This project is created for educational purposes. The content about Cheryl Strayed and "Wild" is provided for literary analysis and discussion.

## Credits

- **Astro Framework**: https://astro.build
- **Book**: Wild by Cheryl Strayed
- **Design**: Dark wilderness aesthetic with modern UI/UX principles

## Contact & Support

For issues or questions about the portfolio, please refer to the Astro documentation at https://docs.astro.build

---

**Ready to explore Wild through multiple literary lenses!** 📚✨
