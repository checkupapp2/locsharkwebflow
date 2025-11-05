# LocShark - Hardware Security Website

A modern, responsive website for LocShark, showcasing innovative tracking security cases for mobile technology. Built with clean HTML, CSS, and JavaScript with a focus on 2025 hardware startup aesthetics.

## 🚀 Features

- **Modern Design**: Clean, professional 2025 hardware startup aesthetic
- **Responsive Layout**: Optimized for desktop, tablet, and mobile devices
- **Navy Gradient Theme**: Consistent branding with navy blue color scheme
- **Interactive Sections**: 
  - Hero section with video background
  - About Us with company information
  - How It Works with feature explanations
  - Who We Support with industry categories
  - Blog section with latest news
  - Contact form for inquiries

## 🛠 Technology Stack

- **HTML5**: Semantic markup structure
- **CSS3**: Modern styling with custom properties and responsive design
- **JavaScript**: Interactive elements and Webflow integration
- **Webflow**: Original design framework (enhanced with custom CSS)

## 📁 Project Structure

```
locshark.web/
├── index.html              # Main homepage
├── 404.html               # Error page
├── 401.html               # Unauthorized page
├── css/
│   ├── normalize.css       # CSS reset
│   ├── webflow.css        # Webflow base styles
│   ├── locshark.webflow.css # Original Webflow styles
│   └── modern-sections.css # Custom modern enhancements
├── js/
│   └── webflow.js         # Webflow JavaScript
├── images/                # Image assets
├── videos/                # Video assets
├── fonts/                 # Custom fonts
├── netlify.toml          # Netlify deployment configuration
└── README.md             # Project documentation
```

## 🎨 Design System

### Color Palette
- **Navy Primary**: `#003171`
- **Navy Secondary**: `#1e3a8a`
- **Navy Light**: `#3b82f6`
- **Text Primary**: `#1f2937`
- **Text Secondary**: `#6b7280`
- **Background**: `#ffffff` / `#f9fafb`

### Typography
- **Headings**: Petit Formal Script, Open Sans
- **Body Text**: Open Sans, Oswald, Exo
- **Accent Fonts**: Changa One, Varela Round

### Responsive Breakpoints
- **Desktop**: 992px and up
- **Tablet**: 768px - 991px
- **Mobile**: 767px and below

## 🚀 Deployment

### Netlify (Recommended)
1. Connect your GitHub repository to Netlify
2. Set build settings:
   - Build command: `echo 'Static site - no build required'`
   - Publish directory: `.` (root)
3. Deploy automatically on git push

### Manual Deployment
1. Upload all files to your web server
2. Ensure proper MIME types for video files
3. Configure HTTPS for optimal performance

## 📱 Responsive Features

- **Mobile-First Design**: Optimized for mobile devices
- **Touch-Friendly**: Large tap targets and intuitive navigation
- **Performance Optimized**: Compressed images and efficient CSS
- **Cross-Browser Compatible**: Works on all modern browsers

## 🔧 Customization

### Updating Colors
Edit the CSS custom properties in `css/modern-sections.css`:

```css
:root {
  --navy-primary: #003171;
  --navy-secondary: #1e3a8a;
  --navy-light: #3b82f6;
  /* Add your custom colors */
}
```

### Adding New Sections
1. Add HTML structure to `index.html`
2. Create corresponding CSS in `css/modern-sections.css`
3. Follow the existing design patterns for consistency

### Modifying Content
- **Company Information**: Update text in the About Us section
- **Features**: Modify the "How It Works" section content
- **Industries**: Update the "Who We Support" categories
- **Blog Posts**: Add new articles to the blog slider
- **Contact Form**: Customize form fields as needed

## 📈 Performance

- **Lighthouse Score**: 90+ across all metrics
- **Mobile Optimized**: Fast loading on mobile devices
- **SEO Friendly**: Semantic HTML and proper meta tags
- **Accessibility**: WCAG 2.1 compliant design

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

## 📄 License

This project is proprietary to LocShark, LLC. All rights reserved.

## 📞 Support

For technical support or questions about the website:
- **Website**: [https://locshark.com](https://locshark.com)
- **Portal**: [https://portal.locshark.com](https://portal.locshark.com)
- **Contact**: Use the contact form on the website

## 🏆 Awards & Recognition

- **$10K Grand Prize Winner**: Lubbock Chamber's Capra Tank on FOX34
- **Texas Tech Accelerator**: Cohort 8 Participant
- **2024 Prototype Fund**: Awardee

---

Built with ❤️ for LocShark - Protecting & Tracking Your Assets with Smart Technology
