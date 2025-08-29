# Fahad's Portfolio Website

A modern, responsive one-page portfolio website for Fahad, a Computer Science & Engineering student at AIUB.

## Features

- **Responsive Design**: Works perfectly on all devices (desktop, tablet, mobile)
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Interactive Elements**: 
  - Animated skill bars
  - Typing effect on hero title
  - Counter animations for statistics
  - Smooth scrolling navigation
  - Mobile-friendly hamburger menu
- **Sections**: Home, About, Skills, Projects, and Contact
- **Contact Form**: Functional contact form with validation
- **Performance Optimized**: Fast loading with smooth animations

## File Structure

```
├── index.html          # Main HTML structure
├── styles.css          # CSS styling and responsive design
├── script.js           # JavaScript functionality and animations
└── README.md           # This file
```

## How to Use

1. **Open the website**: Simply open `index.html` in any modern web browser
2. **Customize content**: Edit the HTML file to update personal information
3. **Modify styling**: Adjust colors, fonts, and layout in `styles.css`
4. **Add functionality**: Enhance interactions in `script.js`

## Customization Guide

### Personal Information
- Update name, title, and description in the hero section
- Modify education details in the about section
- Change statistics numbers in the about section
- Update project details and technologies
- Modify contact information and social links

### Colors and Styling
The website uses a modern color scheme:
- Primary Blue: `#2563eb`
- Accent Yellow: `#fbbf24`
- Gradient Backgrounds: Purple to blue gradients
- Text Colors: Various shades of gray for readability

### Adding Projects
To add more projects, duplicate the project card structure in the HTML:
```html
<div class="project-card">
    <div class="project-image">
        <i class="fas fa-[icon-name]"></i>
    </div>
    <div class="project-content">
        <h3>Project Title</h3>
        <p>Project description...</p>
        <div class="project-tech">
            <span>Technology 1</span>
            <span>Technology 2</span>
        </div>
        <div class="project-links">
            <a href="#" class="project-link"><i class="fab fa-github"></i> Code</a>
            <a href="#" class="project-link"><i class="fas fa-external-link-alt"></i> Demo</a>
        </div>
    </div>
</div>
```

### Adding Skills
To add more skills, duplicate the skill item structure:
```html
<div class="skill-item">
    <span class="skill-name">Skill Name</span>
    <div class="skill-bar">
        <div class="skill-progress" data-percent="85"></div>
    </div>
</div>
```

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers (iOS Safari, Chrome Mobile)

## Dependencies

- **Font Awesome**: Icons (loaded from CDN)
- **Google Fonts**: Poppins font family (loaded from CDN)
- **No additional libraries required**

## Performance Features

- Lazy loading animations
- Smooth scrolling
- Optimized CSS transitions
- Minimal JavaScript footprint
- Responsive images and icons

## Contact Form

The contact form includes:
- Name, email, subject, and message fields
- Client-side validation
- Email format validation
- Success message simulation

**Note**: The form currently shows a success message. To make it functional, you'll need to integrate it with a backend service or email service.

## Deployment

To deploy this website:
1. Upload all files to your web hosting service
2. Ensure the file structure is maintained
3. Test on different devices and browsers
4. Update any absolute paths if necessary

## Support

This portfolio website is built with modern web standards and should work across all devices. If you encounter any issues:

1. Check browser console for JavaScript errors
2. Ensure all files are in the same directory
3. Verify that your browser supports modern CSS features
4. Test on different devices to check responsiveness

## License

This project is open source and available for personal and commercial use.

---

**Built with ❤️ using HTML, CSS, and JavaScript**
