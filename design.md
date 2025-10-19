# Design Style Guide - Raflia Ulia Pranoto Portfolio

## Design Philosophy

### Visual Language: "Clean Tech x Human Touch"
The design embodies a harmonious blend of modern technological sophistication with warm, approachable human elements. This reflects Raflia's unique background combining software engineering education with diverse real-world work experience.

### Color Palette
- **Background**: #FFFFFF (Pure White)
- **Primary**: #A1B9FF (Soft Blue - represents tech/coding)
- **Secondary**: #E2E8F0 (Light Gray - neutral balance)
- **Accent**: #C9C1FF (Lavender - creative/human touch)
- **Text**: #1E1E1E (Dark Charcoal - professional readability)

### Typography
- **Primary Font**: Poppins (Modern, clean sans-serif for headings)
- **Secondary Font**: Inter (Highly readable for body text)
- **Font Weights**: 400 (Regular), 600 (Semi-bold)
- **Hierarchy**: Large headings (2.5rem), medium subheadings (1.5rem), body text (1rem)

## Visual Effects & Animations

### Core Animation Libraries Used
1. **Anime.js** - Smooth element animations and transitions
2. **Typed.js** - Typewriter effect for hero introduction
3. **Splitting.js** - Text reveal animations
4. **ECharts.js** - Interactive skills visualization
5. **Splide.js** - Image carousels for work experience
6. **p5.js** - Creative background effects
7. **Matter.js** - Physics-based hover interactions

### Animation Effects
- **Hero Typewriter**: Smooth character-by-character reveal with cursor
- **Scroll Reveal**: Elements fade in when 50% visible with motion blur
- **Hover Transformations**: 
  - Cards scale 1.05x with elevated shadow
  - Buttons gradient shift with smooth color transition
  - Images zoom with overlay text reveal
- **Background Motion**: Subtle parallax with floating geometric shapes
- **Text Effects**: Slide-in headings with staggered letter animation

### Header & Navigation Effect
- **Navigation Bar**: Glass morphism effect with backdrop blur
- **Active State**: Smooth underline animation with color transition
- **Mobile Menu**: Slide-in drawer with staggered item animation

## Component Styling

### Cards Design
- **Border Radius**: 12px (consistent throughout)
- **Shadow**: Soft drop shadow (0 4px 20px rgba(0,0,0,0.1))
- **Hover State**: Increased shadow depth + scale transform
- **Background**: Pure white with subtle border

### Buttons
- **Primary**: Gradient background (A1B9FF to C9C1FF)
- **Hover**: Reverse gradient with scale effect
- **Border Radius**: 8px for modern feel
- **Transition**: 0.3s ease for all states

### Interactive Elements
- **Skill Progress Bars**: Animated fill with color coding
- **Timeline Points**: Pulse animation on hover
- **Form Fields**: Floating label animation
- **Social Links**: Icon morphing on hover

## Layout & Spacing

### Grid System
- **Desktop**: 12-column grid with 24px gutters
- **Tablet**: 8-column grid with 20px gutters  
- **Mobile**: 4-column grid with 16px gutters

### Spacing Scale
- **XS**: 8px (small elements)
- **SM**: 16px (component padding)
- **MD**: 24px (section spacing)
- **LG**: 48px (major section breaks)
- **XL**: 96px (page section dividers)

## Responsive Design

### Breakpoints
- **Mobile**: 320px - 768px
- **Tablet**: 768px - 1024px
- **Desktop**: 1024px+

### Adaptive Features
- **Mobile**: Simplified animations, larger touch targets
- **Tablet**: Optimized layout with touch-friendly interactions
- **Desktop**: Full animation suite with hover effects

## Accessibility

### Color Contrast
- All text maintains 4.5:1 contrast ratio minimum
- Interactive elements have clear focus indicators
- Color is never the only way to convey information

### Motion Preferences
- Respects user's reduced motion settings
- Provides toggle for animation preferences
- Essential content always visible without animation