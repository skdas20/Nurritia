# Quick Start Guide - Nourishiya Website

## 🚀 Get Started in 30 Seconds

### Step 1: Open the Website
Simply double-click `index.html` or drag it into your browser.

### Step 2: Explore
- The carousel will auto-play through 5 slides
- Click the arrows (‹ ›) to navigate manually
- Click the dots at the bottom to jump to any slide
- Use arrow keys on your keyboard for navigation

## ✨ What You'll See

### Hero Carousel (5 Slides)
1. **Main Hero**: "Indian lunches REIMAGINED" with floating product images
2. **Variant 1**: Chicken tikka masala product showcase
3. **Variant 2**: Alternative chicken tikka masala view
4. **Variant 3**: Another product variant
5. **Variant 4**: Final product variant

### Navigation Bar
- Fixed at the top
- Links: Home, Products, Why Nourishiya, Recipes
- "Reach us" button (click to see contact info)

### Made for India Section
- Scroll down to see 3 feature cards
- Cards fade in as you scroll
- Hover over cards for subtle animation

## 🎮 Interactive Features

### Carousel Controls
- **Auto-play**: Changes slides every 5 seconds
- **Pause**: Hover over carousel to pause
- **Manual**: Click ‹ or › buttons
- **Jump**: Click any indicator dot
- **Keyboard**: Use ← → arrow keys

### Buttons
- **Shop flavours**: Orange button (shows "coming soon" alert)
- **Explore more**: Green button (scrolls to features)
- **Reach us**: Top-right button (shows contact info)

### Smooth Scrolling
- Click any navigation link
- Page smoothly scrolls to that section

## 📱 Test Responsive Design

### Desktop View
1. Open in full browser window
2. See all floating images and full carousel

### Tablet View
1. Resize browser to ~800px width
2. See adjusted layout

### Mobile View
1. Resize browser to ~400px width
2. See mobile-optimized layout
3. Simplified hero section
4. Stacked feature cards

## 🎨 Customization Quick Tips

### Change Carousel Speed
Open `script.js` and find:
```javascript
}, 5000); // Change this number (milliseconds)
```

### Change Colors
Open `styles.css` and find:
```css
:root {
    --primary-orange: #C12300;  /* Change this */
    --secondary-green: #67AB2D; /* Change this */
}
```

### Add More Slides
1. Open `index.html`
2. Copy a `<div class="carousel-slide">` block
3. Paste it before the closing `</div>` of `.hero-carousel`
4. Update the image source
5. Add a new indicator button

## 🔧 Troubleshooting

### Images Not Showing?
- Check your internet connection (images load from Figma CDN)
- Wait a few seconds for images to load
- Check browser console for errors (F12)

### Carousel Not Working?
- Make sure JavaScript is enabled
- Check browser console for errors (F12)
- Try refreshing the page (Ctrl+R or Cmd+R)

### Layout Looks Broken?
- Try a different browser (Chrome, Firefox, Safari, Edge)
- Clear browser cache (Ctrl+Shift+Delete)
- Make sure all files are in the same folder

## 📂 File Structure

```
Your Folder/
├── index.html          ← Open this file
├── styles.css          ← Styling
├── script.js           ← Functionality
├── README.md           ← Full documentation
├── CAROUSEL-GUIDE.md   ← Carousel details
├── PROJECT-STRUCTURE.md ← Technical details
└── QUICK-START.md      ← This file
```

## 🎯 Next Steps

1. **Customize Content**: Edit text in `index.html`
2. **Adjust Styling**: Modify colors/fonts in `styles.css`
3. **Add Features**: Extend functionality in `script.js`
4. **Deploy**: Upload to your web hosting

## 💡 Pro Tips

### Keyboard Shortcuts
- `←` Previous slide
- `→` Next slide
- `F12` Open developer tools
- `Ctrl+R` Refresh page

### Best Practices
- Test in multiple browsers
- Check mobile view
- Verify all links work
- Test carousel controls
- Check loading speed

## 📚 Learn More

- **README.md**: Complete project overview
- **CAROUSEL-GUIDE.md**: Detailed carousel documentation
- **PROJECT-STRUCTURE.md**: Technical architecture

## 🎉 You're Ready!

The website is fully functional and ready to use. Explore, customize, and enjoy!

---

**Need Help?**
- Check the browser console (F12) for errors
- Review the documentation files
- Verify all files are in the same directory
