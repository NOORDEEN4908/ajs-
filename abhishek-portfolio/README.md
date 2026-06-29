# Abhishek JS — Portfolio Website

A modern, animated portfolio built with React + TypeScript + Tailwind CSS + Framer Motion.

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build
```

## 🖼️ Adding Your Photo

1. Place your profile photo at: `public/profile.jpg`
   - Recommended: square crop, minimum 400×400px

## 🎨 Adding Portfolio Images

1. Create folder: `public/portfolio/`
2. Add images named `1.jpg`, `2.jpg`, ... `12.jpg` (matching project IDs in `src/components/Portfolio.tsx`)
3. Update the `projects` array in `Portfolio.tsx` with real image paths if needed

## 📝 Customizing Content

| File | What to change |
|------|----------------|
| `src/components/Hero.tsx` | Stats, tagline |
| `src/components/About.tsx` | Bio, contact details |
| `src/components/Experience.tsx` | Jobs, education, certifications |
| `src/components/Skills.tsx` | Skill levels, tools |
| `src/components/Portfolio.tsx` | Projects, categories |
| `src/components/Contact.tsx` | Contact info, social links |

## 🎨 Design System

- **Font**: Space Grotesk (body) + Syne (headings)
- **Primary color**: Purple `#9b59f5`
- **Accent**: Cyan `#6ee7f7`
- **Background**: `#080810`

## 📦 Tech Stack

- React 18 + TypeScript
- Vite
- Tailwind CSS
- Framer Motion (animations)
- Lucide React (icons)
