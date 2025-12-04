# Futuristic Portfolio Website

A stunning, animated personal portfolio website featuring particle backgrounds, parallax scrolling, 3D card effects, and modern interactive features.

## ✨ Features

### Visual Effects
- **Animated Particle Background** - Interactive particle system with mouse interaction
- **Parallax Scrolling** - Smooth depth effects on scroll
- **3D Card Animations** - Project cards with tilt effects on hover
- **Glassmorphism Design** - Modern frosted glass aesthetic
- **Glowing Effects** - Neon-style glows and highlights
- **Smooth Transitions** - Polished animations throughout

### Functional Features
- **Typing Animation** - Auto-typing tagline with multiple phrases
- **Scroll Progress Indicator** - Visual progress bar at top
- **Project Filtering** - Filter projects by technology category
- **Email Copy** - One-click email address copying
- **Resume Download** - Downloadable resume/CV
- **Contact Form** - Working form with EmailJS integration
- **Smooth Navigation** - Animated scroll to sections
- **Responsive Design** - Works on all devices

## 🚀 Getting Started

### 1. Basic Setup
Simply open `index.html` in your browser to view the website locally.

### 2. Customize Your Content

#### Update Personal Information
Edit `script.js` to change your email and typing texts:
```javascript
const CONFIG = {
    email: 'your-email@example.com',
    typingTexts: [
        'Your Title 1',
        'Your Title 2',
        'Your Title 3'
    ]
};
```

#### Add Your Resume
1. Add your resume PDF file to the project folder
2. Name it `resume.pdf` (or update the path in `script.js`)

#### Update Projects
Edit the project cards in `index.html`:
- Change project titles, descriptions, and tech stacks
- Update `data-category` attributes for filtering (web, ai, blockchain, mobile)
- Add real project links

#### Update Skills
Edit the skills section in `index.html` to reflect your actual skills.

#### Update Social Links
Replace the placeholder links in the Contact section:
- GitHub: `https://github.com/yourusername`
- LinkedIn: `https://linkedin.com/in/yourusername`
- Twitter: `https://twitter.com/yourusername`

### 3. Setup Contact Form (Optional)

To enable real email sending via the contact form:

1. Sign up for a free account at [EmailJS](https://www.emailjs.com/)
2. Create an email service and template
3. Get your Service ID, Template ID, and Public Key
4. Update `script.js`:
```javascript
const CONFIG = {
    emailjs: {
        serviceId: 'YOUR_SERVICE_ID',
        templateId: 'YOUR_TEMPLATE_ID',
        publicKey: 'YOUR_PUBLIC_KEY'
    },
    // ...
};
```

**Note:** The form works in demo mode without EmailJS - it just won't send real emails.

## 📁 File Structure

```
portfolio-website/
├── index.html          # Main HTML structure
├── styles.css          # All styles and animations
├── script.js           # JavaScript functionality
├── resume.pdf          # Your resume (add this)
└── README.md           # This file
```

## 🎨 Customization

### Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --color-primary: #00d9ff;      /* Cyan */
    --color-secondary: #a855f7;    /* Purple */
    --color-accent: #00ff88;       /* Green */
    /* ... */
}
```

### Fonts
The site uses Google Fonts (Outfit). To change:
1. Update the Google Fonts link in `index.html`
2. Change `--font-family` in `styles.css`

### Particle Settings
Adjust particle count and behavior in `script.js`:
```javascript
this.particleCount = 100;  // Number of particles
this.mouse.radius = 150;   // Mouse interaction radius
```

## 🌐 Deployment

### GitHub Pages
1. Create a new repository on GitHub
2. Push your code:
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/portfolio.git
git push -u origin main
```
3. Go to Settings → Pages
4. Select `main` branch as source
5. Your site will be live at `https://yourusername.github.io/portfolio/`

### Other Hosting
Upload all files to any static hosting service:
- Netlify
- Vercel
- Cloudflare Pages
- AWS S3

## 🔧 Browser Support

- Chrome/Edge (recommended)
- Firefox
- Safari
- Opera

**Note:** For best performance, use a modern browser with hardware acceleration enabled.

## 📝 To-Do

- [ ] Add your actual resume PDF
- [ ] Update project information with real projects
- [ ] Replace social media links
- [ ] Configure EmailJS for contact form
- [ ] Add your profile image (optional)
- [ ] Customize colors to your preference

## 💡 Tips

1. **Performance**: The particle animation is GPU-accelerated but may impact battery on laptops
2. **Content**: Keep project descriptions concise (2-3 lines max)
3. **Images**: Add project screenshots for better visual appeal
4. **SEO**: Update meta tags in `index.html` for better search visibility

## 📄 License

Feel free to use this template for your personal portfolio!

---

Built with ❤️ using HTML, CSS, and JavaScript
