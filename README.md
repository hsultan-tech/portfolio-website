# Hamad Sultan - Portfolio Website

A modern, responsive portfolio website showcasing my experience as a Machine Learning Engineer and Data Scientist.

![Portfolio Preview](https://img.shields.io/badge/Status-Live-brightgreen)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## 🌟 Features

- **Responsive Design**: Fully responsive across all devices (desktop, tablet, mobile)
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Interactive Elements**: Smooth scrolling, hover effects, and dynamic content
- **Performance Optimized**: Fast loading times and optimized assets
- **Accessibility**: Semantic HTML and keyboard navigation support
- **SEO Friendly**: Proper meta tags and semantic structure

## 📁 Project Structure

```
portfolio-website/
├── index.html          # Main HTML structure
├── styles.css          # All styling and animations
├── script.js           # Interactive functionality
└── README.md           # Project documentation
```

## 🚀 Quick Start

### Option 1: Open Directly in Browser

1. Navigate to the project directory:
   ```bash
   cd portfolio-website
   ```

2. Open `index.html` in your preferred browser:
   ```bash
   # On macOS
   open index.html
   
   # On Linux
   xdg-open index.html
   
   # On Windows
   start index.html
   ```

### Option 2: Using a Local Server (Recommended)

Using Python:
```bash
# Python 3
python3 -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Using Node.js (with http-server):
```bash
# Install http-server globally (one time)
npm install -g http-server

# Run server
http-server -p 8000
```

Using VS Code:
- Install the "Live Server" extension
- Right-click on `index.html` and select "Open with Live Server"

Then open your browser and navigate to `http://localhost:8000`

## 🎨 Customization

### Updating Content

1. **Personal Information**
   - Edit contact details in the `<nav>` and `<footer>` sections
   - Update social media links (GitHub, LinkedIn)

2. **Work Experience**
   - Modify the `.timeline-item` sections in the Experience section
   - Add or remove positions as needed

3. **Projects**
   - Edit the `.project-card` sections
   - Update project links and descriptions

4. **Skills**
   - Modify the `.skill-category` sections
   - Add or remove technologies

### Changing Colors

Edit the CSS variables in `styles.css`:

```css
:root {
    --primary: #6366f1;        /* Main brand color */
    --primary-dark: #4f46e5;   /* Darker variant */
    --primary-light: #818cf8;  /* Lighter variant */
    --secondary: #10b981;      /* Accent color */
    /* ... more variables */
}
```

### Modifying Animations

Adjust animation timing in `styles.css`:

```css
--transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
```

## 📧 Contact Form

The contact form currently uses a `mailto:` link to open the user's default email client. To implement a backend:

1. **Using FormSpree** (Easiest):
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```

2. **Using Netlify Forms**:
   ```html
   <form name="contact" method="POST" data-netlify="true">
   ```

3. **Custom Backend**:
   - Set up a backend server (Node.js, Python Flask, etc.)
   - Update the form submission handler in `script.js`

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
3. Go to Settings > Pages > Select `main` branch
4. Your site will be live at `https://yourusername.github.io/portfolio/`

### Netlify

1. Sign up at [netlify.com](https://www.netlify.com)
2. Drag and drop your `portfolio-website` folder
3. Your site will be live instantly with a custom URL

### Vercel

1. Install Vercel CLI:
   ```bash
   npm i -g vercel
   ```
2. Deploy:
   ```bash
   vercel
   ```

## 🛠️ Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript (ES6+)**: Interactive functionality
- **Font Awesome**: Icons
- **Google Fonts**: Inter font family

## ✨ Features Breakdown

### Navigation
- Fixed navigation bar with smooth scrolling
- Mobile-responsive hamburger menu
- Active section highlighting

### Hero Section
- Animated typing effect
- Floating cards with animations
- Scroll indicator

### About Section
- Animated statistics counter
- Education card with coursework
- Responsive grid layout

### Experience Section
- Timeline layout with markers
- Technology tags
- Hover effects and animations

### Projects Section
- Project cards with descriptions
- External links (GitHub, live demo)
- Highlight sections for achievements

### Skills Section
- Categorized skills
- Icon-based layout
- Hover interactions

### Contact Section
- Contact form with validation
- Multiple contact methods
- Social media links

## 🎯 Performance Optimization

- Minify CSS and JavaScript for production
- Optimize images (use WebP format when possible)
- Enable browser caching
- Use CDN for Font Awesome and Google Fonts

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio!

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Hamad Sultan**
- Email: hsultan@uwaterloo.ca
- LinkedIn: [linkedin.com/in/hamad-sultan](https://linkedin.com/in/hamad-sultan)
- GitHub: [github.com/hsultan-tech](https://github.com/hsultan-tech)

## 🙏 Acknowledgments

- Font Awesome for icons
- Google Fonts for typography
- Inspiration from modern portfolio designs

---

⭐️ If you like this project, please give it a star on GitHub!

Built with ❤️ by Hamad Sultan
