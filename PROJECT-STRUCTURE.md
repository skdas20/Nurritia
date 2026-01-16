# Nourishiya Website - Project Structure

## File Overview

```
nourishiya-website/
├── index.html              # Main HTML structure
├── styles.css              # All styling and responsive design
├── script.js               # Interactive functionality and carousel
├── README.md               # Project documentation
├── CAROUSEL-GUIDE.md       # Carousel-specific guide
└── PROJECT-STRUCTURE.md    # This file
```

## HTML Structure (index.html)

### Navigation Bar
```html
<nav class="navbar">
  - Home link
  - Products link
  - Why Nourishiya link
  - Recipes link
  - Reach us button
</nav>
```

### Hero Section with Carousel
```html
<section class="hero">
  <div class="hero-carousel">
    - 5 carousel slides
    - Each slide contains either:
      * Full hero content (Slide 1)
      * Product variant image (Slides 2-5)
  </div>
  - Previous/Next buttons
  - Indicator dots
</section>
```

### Made for India Section
```html
<section class="made-for-india">
  - Section tagline
  - Section title
  - 3 feature cards:
    1. High protein & fibre
    2. Ready in 10 minutes
    3. Authentic Indian flavours
</section>
```

## CSS Architecture (styles.css)

### 1. Global Styles
- CSS Reset
- CSS Custom Properties (colors)
- Base body styles

### 2. Navigation Styles
- Fixed navbar with rounded design
- Navigation links
- Reach us button

### 3. Hero Section Styles
- Carousel container
- Slide transitions
- Background blur effects
- Product image positioning
- Text styling (titles, descriptions)
- CTA buttons

### 4. Carousel Controls
- Previous/Next buttons
- Indicator dots
- Hover effects

### 5. Made for India Section
- Section headers
- Feature card grid
- Card styling and hover effects

### 6. Responsive Breakpoints
- Desktop: Default (1024px+)
- Tablet: 768px - 1024px
- Mobile: 480px - 768px
- Small Mobile: < 480px

## JavaScript Functionality (script.js)

### 1. Carousel System
```javascript
- showSlide(index)           # Main slide switching function
- Next/Previous controls     # Button click handlers
- Indicator controls         # Dot click handlers
- Auto-play functionality    # 5-second intervals
- Keyboard navigation        # Arrow key support
```

### 2. Navigation
```javascript
- Smooth scrolling           # For nav links
- Active link highlighting   # Based on scroll position
```

### 3. Interactive Elements
```javascript
- Reach us button            # Contact alert
- CTA buttons                # Shop/Explore actions
- Parallax effects           # Floating images
```

### 4. Animations
```javascript
- Intersection Observer      # Fade-in for feature cards
- Scroll-based animations    # Parallax for images
- Page load animation        # Smooth fade-in
```

## Design System

### Colors
```css
--primary-orange: #C12300    /* Main brand color */
--secondary-green: #67AB2D   /* CTA button color */
--white: #FFFFFF             /* Background */
--black: #000000             /* Text */
--light-brown: rgba(78, 49, 15, 0.56)  /* Blur effects */
```

### Typography
```css
Poppins:
- Regular (400)   # Body text
- Bold (700)      # Headings, buttons
- Extra Bold (800) # Special emphasis

Changa:
- Regular (400)   # Subtitle
- Extra Bold (800) # Main hero title
```

### Spacing
- Navbar padding: 15px - 40px
- Section padding: 80px vertical
- Card padding: 40px 30px
- Button padding: 15px - 50px

### Border Radius
- Navbar: 500px (pill shape)
- Buttons: 18px - 50px
- Feature cards: 50px
- Carousel controls: 50% (circle)

## Image Assets

All images are loaded from Figma CDN:

### Main Hero Images (Slide 1)
- Main product: 773x773px
- Floating images: Various sizes (149px - 321px)
- Side images: 593x593px

### Carousel Slides (Slides 2-5)
- Full-width product variant images
- Optimized for web display

## Responsive Behavior

### Desktop (1024px+)
- Full navigation bar
- Large hero images
- 3-column feature grid
- Large carousel controls

### Tablet (768px - 1024px)
- Adjusted navigation
- Medium hero images
- 2-column feature grid
- Medium carousel controls

### Mobile (< 768px)
- Stacked navigation
- Simplified hero (no floating images)
- Single-column feature grid
- Small carousel controls

## Performance Optimizations

1. **CSS**
   - Efficient selectors
   - Hardware-accelerated transforms
   - Minimal repaints

2. **JavaScript**
   - Event delegation
   - Debounced scroll handlers
   - Efficient DOM queries

3. **Images**
   - Figma CDN delivery
   - Appropriate sizing
   - Lazy loading ready

## Browser Compatibility

### Fully Supported
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Features Used
- CSS Grid
- CSS Flexbox
- CSS Custom Properties
- Intersection Observer API
- ES6 JavaScript

## Future Enhancements

### Potential Additions
1. Product catalog page
2. Shopping cart functionality
3. Contact form
4. Blog/recipes section
5. User authentication
6. Payment integration
7. Product reviews
8. Social media integration

### Performance Improvements
1. Image lazy loading
2. Code splitting
3. Service worker for offline support
4. WebP image format
5. Critical CSS inlining

## Development Workflow

### Making Changes

1. **Update HTML**: Modify structure in `index.html`
2. **Update Styles**: Edit `styles.css` for visual changes
3. **Update Functionality**: Modify `script.js` for behavior changes

### Testing

1. Open `index.html` in browser
2. Test all carousel controls
3. Test responsive breakpoints
4. Test all interactive elements
5. Check browser console for errors

### Deployment

1. Upload all files to web server
2. Ensure proper MIME types
3. Enable HTTPS
4. Test in production environment

## Support

For questions or issues:
1. Check CAROUSEL-GUIDE.md for carousel-specific help
2. Review README.md for general information
3. Inspect browser console for errors
4. Verify all files are properly uploaded
