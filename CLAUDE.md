# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static website for Approach Labs AI built with vanilla HTML, CSS, and designed for deployment on Netlify. The site features a clean, modern design with a homepage showcasing the company mission and a contact page with a Netlify-powered form.

## Architecture

### File Structure
- `index.html` - Homepage with hero section and company mission
- `contact.html` - Contact page with Netlify form integration
- `css/style.css` - All styling with responsive design
- `images/` - Static image assets (currently empty)
- `js/` - JavaScript directory (currently empty)

### Key Technologies
- **Static HTML/CSS**: No build process required
- **Netlify Forms**: Contact form uses `data-netlify="true"` attribute for form handling
- **Responsive Design**: Mobile-first CSS with breakpoints at 768px and 480px
- **Google Fonts**: Libre Baskerville for headings, Almarai for body text
- **Professional Theme**: Single-page design focused on visual and functional accuracy

### Design System

#### Typography
- **Headings**: Libre Baskerville, 400 weight, normal style, 1.2em line-height, -0.02em letter-spacing
  - Use sizes H1–H4 as per design specifications
- **Body Text**: Almarai, 400 weight, normal style, 1.5em line-height, 16px base font size

#### Colors
- **Accent Color**: #FFC700 (yellow)
- **Additional Colors**: Use dark/light variants per design palette
- **Base Colors**: Black (#000, #333) and gray (#666, #f5f5f5) for supporting elements

#### Components
- **Buttons**: Almarai font, 1rem size, pill-shaped design, padding 1.2em vertical / 2em horizontal
- **Form Fields**: Filled style, pill-shaped, 1px border, medium padding
- **Layout**: CSS Grid and Flexbox for responsive layouts
- **Container**: Reusable container class (max-width: 1200px), consistent padding/margins

#### Images
- **Primary Icon**: `/images/approach-labs-icon-rounded-modern.jpg`
- **Additional Assets**: Located in `/images/` directory (list all available images in repo)

## Development Workflow

### Local Development
No build process required. Simply open HTML files in a browser or use a local server:
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .
```

### Deployment
- **Platform**: Netlify
- **Domain**: approachlabsai.com
- **Build Command**: None (static site)
- **Publish Directory**: Root directory
- **Forms**: Handled automatically by Netlify

### Making Changes
1. Edit HTML files directly for content changes
2. Modify `css/style.css` for styling updates - place all global CSS here
3. Use `/js` directory for any interactive functionality
4. Reference images from local `/images/` folder
5. Test responsiveness at mobile breakpoints (768px, 480px)
6. Ensure contact form maintains `data-netlify="true"` attribute

### Design Implementation Requirements
- **Structure**: Single-page design with professional theme
- **HTML**: Use semantic, accessible HTML structure
- **Typography**: Implement Libre Baskerville for headings, Almarai for body text
- **Colors**: Use #FFC700 accent color and supporting palette
- **Components**: 
  - Buttons: Pill-shaped with Almarai font, 1rem size, 1.2em/2em padding
  - Form fields: Filled, pill-shaped, 1px border, medium padding
- **Content Sections**: Homepage should include headline, sub-head, contact section, footer
- **Assets**: All images should be referenced from `/images/` directory

## Key Components

### Navigation
- Sticky navbar with company logo and two-item menu
- Active state styling for current page
- Responsive design scales on mobile

### Contact Form
- Netlify-integrated form with firstName, lastName, email, and message fields
- Form validation using HTML5 required attributes
- Styled with rounded corners and focus states

### Responsive Breakpoints
- Desktop: Full grid layouts and larger typography
- Tablet (768px): Single column contact layout, adjusted font sizes
- Mobile (480px): Further reduced font sizes and padding

## Contact Information
- Email: contact@approachlabsai.com
- Company: Approach Labs AI
- Focus: AI solutions for businesses and individuals