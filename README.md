# Website with Header and Footer Components

A responsive website with reusable header and footer components across all pages.

## Project Structure

```
/workspace/
├── index.html          # Homepage
├── about.html          # About page
├── services.html       # Services page
├── contact.html        # Contact page
├── header.html         # Header component
├── footer.html         # Footer component
├── services/
│   └── styles.css      # Consolidated CSS file
├── assets/
│   └── js/
│       └── main.js     # JavaScript functionality
└── components/         # Additional components (empty)
```

## Features

### Header Component (`header.html`)
- Responsive navigation menu
- Mobile hamburger menu
- Active page highlighting
- Sticky header design

### Footer Component (`footer.html`)
- Multi-column layout
- Social media links
- Quick navigation links
- Contact information
- Copyright information

### Responsive Design
- Mobile-first approach
- Breakpoints at 768px and 480px
- Flexible grid layouts
- Mobile menu toggle functionality

### CSS Organization
- Single consolidated CSS file in `services/styles.css`
- No duplicate styles
- Organized sections:
  - Global styles
  - Header styles
  - Footer styles
  - Main content styles
  - Form styles
  - Responsive media queries
  - Utility classes

### JavaScript Functionality (`assets/js/main.js`)
- Mobile menu toggle
- Active navigation highlighting
- Component loading (for future use)
- Form validation
- Smooth scrolling
- Intersection Observer animations

## Pages

1. **Homepage** (`index.html`)
   - Hero section
   - Company overview
   - Services preview
   - Call-to-action sections

2. **About Page** (`about.html`)
   - Company story
   - Mission & vision
   - Team members
   - Company values

3. **Services Page** (`services.html`)
   - Detailed service descriptions
   - Web development
   - Mobile applications
   - Digital consulting
   - Support & maintenance

4. **Contact Page** (`contact.html`)
   - Contact information
   - Contact form with validation
   - Business hours
   - Map placeholder

## How to Use

1. **Local Development:**
   ```bash
   # Start a local server
   python3 -m http.server 8000
   # Or use any other local server
   ```

2. **Component Usage:**
   - Header and footer are included directly in each page
   - Components can also be loaded dynamically using JavaScript
   - All styling is centralized in `services/styles.css`

## Responsive Features

- **Desktop (>768px):** Full horizontal navigation
- **Tablet (768px-480px):** Collapsible navigation menu
- **Mobile (<480px):** Stacked layout, larger touch targets

## Browser Compatibility

- Modern browsers (Chrome, Firefox, Safari, Edge)
- IE11+ (with some feature degradation)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Customization

1. **Styling:** Edit `services/styles.css`
2. **Content:** Update individual HTML pages
3. **Navigation:** Modify `header.html` and update all pages
4. **Footer:** Edit `footer.html` and update all pages

## Notes

- All CSS is consolidated in one file to avoid duplication
- Components are included directly in pages for better SEO
- JavaScript provides progressive enhancement
- Form submissions are currently client-side only
- Map integration placeholder provided for future implementation