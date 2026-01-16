# Nourishiya Portfolio Website

A modern, responsive portfolio website for Nourishiya - Indian grain bowls and lunches reimagined.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Hero Carousel**: Auto-playing image carousel with 5 slides showcasing different products
- **Interactive Controls**: Prev/next buttons, indicator dots, and keyboard navigation
- **Modern UI**: Clean, professional design with smooth animations
- **Interactive Elements**: Hover effects, smooth scrolling, and parallax animations
- **Performance Optimized**: Fast loading with real Figma assets

## Design Elements

### Color Palette
- Primary Orange: `#C12300`
- Secondary Green: `#67AB2D`
- White: `#FFFFFF`
- Black: `#000000`
- Light Brown: `rgba(78, 49, 15, 0.56)`

### Typography
- **Poppins**: Main font for body text and UI elements
  - Regular (400)
  - Bold (700)
  - Extra Bold (800)
- **Changa**: Display font for hero titles
  - Regular (400)
  - Extra Bold (800)

## Structure

### Navigation Bar
- Fixed position with rounded design
- Links: Home, Products, Why Nourishiya, Recipes
- Call-to-action "Reach us" button

### Hero Section
- Large hero title: "Indian lunches REIMAGINED."
- **Carousel with 5 slides**:
  1. Main product showcase with floating images
  2-5. Chicken tikka masala variants
- Auto-play carousel (5-second intervals)
- Manual navigation with prev/next buttons
- Keyboard navigation (arrow keys)
- Indicator dots for slide selection
- Product showcase with floating images
- Key features: High protein, High fibre, No preservatives
- Two CTA buttons: "Shop flavours" and "Explore more"

### Made for India Section
- Tagline: "Roz ka khana, thoda aur behtar"
- Three feature cards:
  1. Naturally high in protein & fibre
  2. Ready in 10 minutes
  3. Authentic Indian flavours

## Files

- `index.html` - Main HTML structure
- `styles.css` - All styling and responsive design
- `script.js` - Interactive functionality and animations

## Usage

1. Open `index.html` in a web browser
2. Navigate through sections using the navigation bar
3. Click CTA buttons to explore features

## Customization

### Adding Real Images
Replace placeholder images in `index.html`:
```html
<img src="your-image-url.jpg" alt="Description">
```

### Modifying Colors
Update CSS variables in `styles.css`:
```css
:root {
    --primary-orange: #C12300;
    --secondary-green: #67AB2D;
}
```

### Adding Sections
Add new sections in `index.html` and style them in `styles.css`

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

- Optimized CSS with minimal redundancy
- Efficient JavaScript with event delegation
- Lazy loading ready for images
- Smooth animations using CSS transforms

## Future Enhancements

- Add actual product images from Figma
- Implement contact form
- Add product catalog
- Integrate e-commerce functionality
- Add blog/recipes section

## Credits

Design based on Figma file: Portfolio
Built with HTML, CSS, and vanilla JavaScript
