# Nourishiya Website - Carousel Guide

## Hero Carousel Implementation

The website features a fully functional hero carousel with 5 slides pulled directly from your Figma design.

### Carousel Slides

1. **Slide 1 (Main)**: Full hero section with "Indian lunches REIMAGINED" title, floating product images, and CTA buttons
2. **Slide 2**: Chicken tikka masala variant 1
3. **Slide 3**: Chicken tikka masala variant 2
4. **Slide 4**: Chicken tikka masala variant 3
5. **Slide 5**: Chicken tikka masala variant 4

### Navigation Options

#### 1. Auto-Play
- Automatically advances every 5 seconds
- Pauses when you hover over the carousel
- Resumes when you move your mouse away

#### 2. Manual Controls
- **Previous Button (‹)**: Click to go to the previous slide
- **Next Button (›)**: Click to go to the next slide
- Located on the left and right sides of the carousel

#### 3. Indicator Dots
- 5 dots at the bottom of the carousel
- Click any dot to jump directly to that slide
- Active slide is highlighted with a filled dot

#### 4. Keyboard Navigation
- **Left Arrow Key**: Go to previous slide
- **Right Arrow Key**: Go to next slide

### Customization

#### Change Auto-Play Speed
In `script.js`, find this line:
```javascript
}, 5000); // 5000 = 5 seconds
```
Change `5000` to any value in milliseconds (e.g., `3000` for 3 seconds)

#### Disable Auto-Play
In `script.js`, comment out or remove these lines:
```javascript
let autoplayInterval = setInterval(() => {
    showSlide(currentSlide + 1);
}, 5000);
```

#### Change Transition Speed
In `styles.css`, find:
```css
transition: opacity 0.6s ease, visibility 0.6s ease;
```
Change `0.6s` to your preferred duration

### Styling

#### Control Buttons
- Background: Orange (#C12300)
- Size: 60px × 60px (desktop)
- Hover effect: Scales up and becomes fully opaque

#### Indicators
- Inactive: White with orange border
- Active: Solid orange
- Hover: Scales up slightly

### Mobile Responsiveness

The carousel is fully responsive:
- **Desktop**: Full-size controls and indicators
- **Tablet**: Medium-size controls (50px)
- **Mobile**: Smaller controls (40px on phones, 35px on small phones)

### Browser Support

Works on all modern browsers:
- Chrome ✓
- Firefox ✓
- Safari ✓
- Edge ✓

### Performance

- Smooth transitions using CSS opacity
- No layout shifts during slide changes
- Optimized images from Figma CDN
- Minimal JavaScript for carousel logic

## Troubleshooting

### Images Not Loading
If images don't load, the Figma API URLs may have expired. To refresh:
1. Run the PowerShell command to fetch new URLs
2. Update the image `src` attributes in `index.html`

### Carousel Not Working
1. Check browser console for JavaScript errors
2. Ensure all carousel slides have the class `carousel-slide`
3. Verify the first slide has the `active` class

### Auto-Play Not Pausing
Make sure the `.hero-carousel` element exists and the event listeners are properly attached in `script.js`
