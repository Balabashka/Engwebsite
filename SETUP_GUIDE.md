# Astro Wild Portfolio - Quick Start Guide

## 🚀 Getting Started

Your complete Astro literary analysis portfolio is ready! Follow these steps:

### Step 1: Install Dependencies
```bash
cd c:\Users\balab\Documents\Engwebsite
npm install
```

### Step 2: Start Development Server
```bash
npm run dev
```

Visit `http://localhost:3000` in your browser to see your site live!

### Step 3: Build for Production
When ready to deploy:
```bash
npm run build
npm run preview
```

## 📁 Project Structure Quick Reference

```
src/
├── pages/
│   ├── index.astro (Home)
│   ├── about.astro (About Cheryl Strayed)
│   ├── concept-map.astro (Visual Theme Map)
│   └── blogs/ (Your 4 Blog Posts)
│       ├── reader-response.astro ✓ Your assignment
│       ├── archetypal-theory.astro ✓ Your assignment
│       ├── feminist-theory.astro ✓ Your assignment
│       └── theory-reflection.astro ✓ New (your style)
├── components/ (Reusable UI pieces)
├── layouts/ (Page wrapper)
└── styles/ (Global CSS)

public/images/ (Placeholder images)
```

## 🎨 What's Included

✅ **Home Page**
- Eye-catching hero with your thesis
- "How I Plan to Explore This Book" section
- 5 major theme cards (Grief & Loss, Self-Discovery, etc.)
- Preview cards for all 4 blog posts

✅ **4 Blog Posts**
- Which Literary Theory Best Reveals on "Wild" (your assignment, exact text)
- Archetypal Theory (your assignment, exact text)
- Feminist Theory (your assignment, exact text)
- Postcolonial Theory (written in your style, ~700 words)
- Each includes: theory tag, reading time, related posts, key quotes

✅ **About Page**
- Full biography of Cheryl Strayed
- Her books and writing style
- Interesting facts and significance
- Beautiful card-based layout

✅ **Concept Map Page**
- Interactive concept map showing all themes
- Detailed explanations of how themes connect
- Information about what concept maps are and why they help

✅ **Navigation & Design**
- Sticky navbar with dropdown blog menu
- Mobile hamburger menu
- Dark wilderness aesthetic (forest green, orange, beige)
- Scroll progress bar
- Smooth animations and hover effects
- Fully responsive (mobile, tablet, desktop)

## 🛠️ Customization Tips

### Change Colors
Edit `src/styles/global.css` (line 1-10):
```css
:root {
  --color-forest-green: #1b4332;  /* Change this */
  --color-orange-accent: #d97706;  /* Or this */
}
```

### Update Blog Content
Edit the `.astro` files in `src/pages/blogs/` directly with your favorite editor.

### Add Images
Replace SVG placeholders in `public/images/`:
- `author-placeholder.jpg` → Your photo of Cheryl Strayed
- `concept-map.png` → Your concept map diagram
- `trail-placeholder.jpg` → Pacific Crest Trail photo

### Modify Text
- Home page: Edit `src/pages/index.astro`
- About page: Edit `src/pages/about.astro`
- Concept map: Edit `src/pages/concept-map.astro`

## 📊 Content Overview

**Your Blog Posts** (All Using Your Original Text)
1. Which Theory - Postcolonial reading and questions
2. Archetypal - Rebirth pattern + portfolio plan
3. Feminist - Gender expectations and independence
4. Postcolonial - Colonial ideas and Indigenous history

Each blog post includes:
- Full text of your assignment
- Theory explanation box
- Related posts sidebar
- Key quotes/concepts sidebar
- Reading time estimate
- Publication date

## 🌐 Deployment Options

Once you run `npm run build`, you can deploy to:
- **Vercel** (fastest, Astro-optimized)
- **Netlify** (easy GitHub integration)
- **GitHub Pages** (free hosting)
- **Any static hosting** (the `dist/` folder)

## 📚 Resources

- **Astro Docs**: https://docs.astro.build
- **About Your Book**: *Wild* by Cheryl Strayed (2012)
- **Literary Theories**: Examples and definitions are in your blog posts

## ✨ Key Features Highlights

🎯 **Dark Wilderness Aesthetic**
- Forest green (#1b4332) for that Wild feeling
- Orange accents (#d97706) for energy
- Beige text (#e8d5c4) for readability
- Smooth fade-in animations

📱 **Mobile Perfect**
- Hamburger menu on small screens
- Responsive grid layouts
- Touch-friendly buttons
- Readable on all devices

🎨 **Beautiful Components**
- Hero section with gradient background
- Blog cards with hover effects
- Theme cards that light up
- Interactive concept map
- Smooth scroll progress bar

## 🔥 Pro Tips

1. **Hot Reload**: Save files and see changes instantly (npm run dev)
2. **Mobile Preview**: Open DevTools (F12) → Toggle device toolbar
3. **Performance**: Site is super fast (static generation)
4. **Animations**: Try hovering over cards and scrolling!

## 📞 Troubleshooting

**Port already in use?**
```bash
npm run dev -- --port 3001
```

**Need to rebuild?**
```bash
npm run build
```

**Want to clean everything and start fresh?**
```bash
rm -r node_modules dist
npm install
npm run dev
```

## 🎉 Ready!

Your Astro Wild portfolio is complete and ready to use. The project structure is clean, well-organized, and easy to customize.

**Start with:** `npm install && npm run dev`

Enjoy your beautiful literary analysis website! 🌲✨

---

**Questions?** Check the README.md file for more detailed information about the project structure and features.
