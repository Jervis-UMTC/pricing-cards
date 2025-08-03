# Pricing Page

A modern, responsive pricing page built with HTML and CSS featuring three pricing tiers with an elegant dark theme design.

## 🎨 Features

- **Modern Dark Theme**: Clean, professional dark UI design
- **Responsive Layout**: Adapts seamlessly to different screen sizes
- **Interactive Cards**: Hover effects and smooth animations
- **Popular Plan Highlight**: Visual emphasis on the most popular plan
- **Font Awesome Icons**: Professional iconography throughout
- **CSS Grid Layout**: Modern, flexible grid system
- **Smooth Animations**: CSS transitions and keyframe animations
- **Customer Testimonial**: Social proof section with user feedback

## 📋 Plan Features

### Basic Plan - $9/month
- 5 Projects
- 20GB Storage
- Basic Support
- Email Notifications

### Pro Plan - $29/month (Most Popular)
- 5 Projects
- 20GB Storage
- Basic Support
- Email Notifications
- ✅ Advanced Analytics

### Enterprise Plan - $79/month
- 5 Projects
- 20GB Storage
- Basic Support
- Email Notifications
- ✅ Advanced Analytics
- ✅ Custom Domain

## 🚀 Getting Started

1. **Clone or Download** the files to your local machine
2. **Open** `index.html` in your web browser
3. **Or use Live Server** in VS Code for development

### File Structure
```
pricing-page/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and animations
└── README.md          # Documentation (this file)
```

## 🛠️ Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with:
  - CSS Grid & Flexbox
  - CSS Custom Properties (Variables)
  - CSS Animations & Transitions
  - Responsive Design
- **Font Awesome 7.0**: Icons and visual elements

## 🎯 Browser Support

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+

## 📱 Responsive Breakpoints

- **Desktop**: 1200px+ (3 columns)
- **Tablet**: 768px - 1199px (2-3 columns)
- **Mobile**: < 768px (1 column, reduced scale effects)

## 🎨 Color Scheme

The design uses a carefully crafted color palette:

- **Primary Green**: `#4ade80` (Buttons, highlights)
- **Primary Dark**: `#22c55e` (Hover states)
- **Primary Light**: `#86efac` (Gradients)
- **Background Dark**: `#1a1a1a` (Main background)
- **Card Background**: `#252525` (Card backgrounds)
- **Text Light**: `#f3f4f6` (Primary text)
- **Text Gray**: `#9ca3af` (Secondary text)
- **Danger Color**: `#ef4444` (Disabled features)

## ⚡ Performance Features

- **Optimized CSS**: Efficient selectors and minimal redundancy
- **CDN Resources**: Font Awesome loaded from reliable CDN
- **Smooth Animations**: Hardware-accelerated transforms
- **Responsive Images**: Properly sized avatar images

## 🔧 Customization

### Changing Colors
Edit the CSS custom properties in `:root`:
```css
:root {
  --primary-color: #4ade80;  /* Change primary color */
  --bg-dark: #1a1a1a;       /* Change background */
  /* ... other variables */
}
```

### Modifying Plan Features
Update the feature lists in `index.html`:
```html
<li>
  <i class="fa fa-check"></i>
  Your Feature Name
</li>
```

### Adjusting Pricing
Change the price amounts in the HTML:
```html
<span class="amount">29</span>
```

## 🐛 Known Issues

- Font Awesome 7.0.0 CDN link may not be stable (consider using 6.4.0)
- Popular card scaling may cause slight layout shifts on smaller screens

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

If you have any questions or need help customizing this pricing page, feel free to:

- Open an issue in the repository
- Contact the development team
- Check the documentation for common solutions

---

**Made with ❤️ for modern web development**
