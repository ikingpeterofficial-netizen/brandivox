# Brandivox - Brand Identity Designer Portfolio

A stunning, interactive portfolio website for Akinsina Peter Pelumi, a brand identity designer based in Ibadan, Nigeria.

## 🎨 Features

- **Custom Cursor System** - Magnetic dot and ring cursor following effect
- **Animated Particles Background** - Floating particles with smooth interactions
- **Magnetic Buttons** - Buttons that respond to mouse movement
- **Scroll Reveal Animations** - Elements fade and slide in as you scroll
- **Interactive Project Cards** - Hover effects with image parallax
- **Animated Skill Bars** - Skill proficiency indicators that animate on scroll
- **Smooth Navigation** - Active section tracking and smooth scrolling
- **Responsive Design** - Beautiful on all devices
- **Dark Luxury Aesthetic** - Modern, premium color scheme

## 📋 Sections

- **Home** - Hero section with introduction and featured work
- **About** - Designer bio, skills, and availability
- **Work** - Portfolio of 12+ brand identity projects
- **Experience** - Work history and timeline
- **Services** - Brand design services offered
- **Contact** - Call-to-action and contact information

## 🚀 Deployment

This project is deployed to GitHub Pages.

### Prerequisites

- Node.js 16+
- npm or yarn

### Local Setup

```bash
# Clone the repository
git clone https://github.com/ikingpeterofficial-netizen/brandivox.git
cd brandivox

# Install dependencies
npm install

# Start development server
npm start
```

The app will open at `http://localhost:3000`

### Build for Production

```bash
# Build the project
npm run build

# Deploy to GitHub Pages
npm run deploy
```

## 📦 Technology Stack

- **React 18** - UI library
- **React Hooks** - State management
- **CSS-in-JS** - Inline styles and CSS animations
- **Google Fonts** - Cormorant Garamond, Bebas Neue, DM Sans

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🔧 Project Structure

```
brandivox/
├── public/
│   └── index.html
├── src/
│   ├── portfolio.jsx      # Main component
│   └── index.js           # React entry point
├── package.json
├── .github/
│   └── workflows/
│       └── deploy.yml     # GitHub Actions deployment
└── README.md
```

## 🎯 Key Components

### Cursor
Custom cursor with magnetic ring effect using `useRef` and `requestAnimationFrame`.

### Particles
Canvas-based floating particles background with smooth animation loops.

### MagBtn
Magnetic button component that moves toward the cursor on hover.

### Reveal
Scroll-triggered reveal animations using `IntersectionObserver`.

### ProjectCard
Interactive project cards with hover effects and parallax image movement.

### SkillBar
Animated skill proficiency bars that fill on scroll.

## 📄 License

© 2025 Akinsina Peter Pelumi. All rights reserved.

## 🔗 Links

- [Behance](https://www.behance.net/official_brandivox)
- [LinkedIn](https://www.linkedin.com/in/akinsina-peter-3916a433b/)
- [Brandivox Services](https://www.behance.net/official_brandivox/services/676261/Brand-Identity-Design)