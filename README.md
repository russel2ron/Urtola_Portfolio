Ron Russel's Portfolio Website

A modern, responsive portfolio website showcasing IT projects, skills, and professional experience. Built with vanilla HTML5, CSS3, and JavaScript featuring parallax scrolling, embedded videos, and mobile-first responsive design.

Features:

Responsive Design: Fully responsive from mobile (480px) to desktop with hamburger menu navigation
Parallax Scrolling: Smooth parallax effect on the hero section
Sticky Navigation: Header stays visible while scrolling with dynamic styling
Embedded Videos: HTML5 video players throughout
Glass-Morphism Design: Modern UI with backdrop-filter effects
Contact Information: Footer with location, phone, email, and social links
Resume Download: Direct PDF download link in skills section

Project Structure:

```
portfolio-template/
├── index.html                 #Landing page
├── home.html                  #Home page with parallax
├── about.html                 #About me section
├── skills.html                #Skills and resume
├── projects.html              #Projects showcase
├── css/
│   ├── home.css               #Home page styles
│   ├── about.css              #About page styles
│   ├── skills.css             #Skills page styles
│   └── projects.css           #Projects page styles
├── js/
│   └── script.js              #Hamburger menu, parallax, interactions
├── img/                       #Images and photos
├── pdf/                       #Resume PDF
└── README.md                  #This file
```

Pages:

Home (`home.html`)
- Hero section with parallax scrolling
- Overview sections for About, Skills, and Projects
- Call-to-action buttons linking to other pages

About (`about.html`)
- Personal bio and background
- Educational history timeline
- Fun facts section
- Glass-card design elements

Skills (`skills.html`)
- Core competencies checklist
- Programming languages with progress bars
- Additional skills section
- Resume PDF download button

Projects (`projects.html`)
- Featured video projects (multimedia skit & PSA)
- Project showcase cards
- Tech stack badges
- Project descriptions and links

How to run locally:

Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (required for smooth performance)

Option 1: Using Python
```bash
# Python 3.x
python -m http.server 8000

# Python 2.x
python -m SimpleHTTPServer 8000
```

Option 2: Using Node.js (http-server)
```bash
# Install http-server globally
npm install -g http-server

# Navigate to project directory
cd portfolio-template

# Start server
http-server
```

Option 3: Using VS Code Live Server
1. Install "Live Server" extension in VS Code
2. Right-click on `home.html` or `index.html`
3. Select "Open with Live Server"

Option 4: Direct File Opening
Simply open `home.html` in your browser. Note: Some features may require a local server.

Access the Website
Open your browser and navigate to:
- `http://localhost:8000` (Python)
- `http://localhost:8080` (http-server)
- Live Server will show the port in VS Code output

Design System:

Color Scheme:
- Primary Blue: `#4A70A9` - Headers and accents
- Secondary Blue: `#8FABD4` - Body text and borders
- Light Background: `#f6edee` - Page background
- White: `#EFECE3` - Accent text

Typography:
- Headers: Trajan Pro (serif)
- Body: EB Garamond (serif)
- Fallback: Sans-serif

Credits:

Images & Icons:
- Font Awesome: https://fontawesome.com/ - Icon library (v6+)
- Personal Photos: Ron Russel Urtola
- Project Images: Personal work and projects

Fonts:
- Trajan Pro: https://www.cdnfonts.com/trajan-pro
- EB Garamond: https://www.cdnfonts.com/eb-garamond

Music & Media:
- Videos: Personal projects and multimedia works
  - Multimedia Skit (multimedia.MOV)
  - PSA - Gaming Addiction Awareness (psa.mp4)

Libraries & Tools:
- HTML5: Semantic markup
- CSS3: Modern styling with flexbox, grid, and animations
- JavaScript (Vanilla): No frameworks - pure ES6+

Technologies Used:

- Frontend: HTML5, CSS3, JavaScript ES6+
- Icons: Font Awesome 6+
- Video Embedding: HTML5 Video Player
- Maps: Google Maps iFrame
- Fonts: Google Fonts / CDN Fonts
- Browser Support All modern browsers (Chrome, Firefox, Safari, Edge)

Features Breakdown:

Parallax Scrolling:
- Smooth parallax effect on hero section
- JavaScript scroll event listener with requestAnimationFrame
- CSS-based parallax background layers

Hamburger Navigation:
- Mobile-first responsive menu
- Toggle animation with rotate transform
- Click-outside detection to close menu
- Active state management

Responsive Design:
- Mobile-first approach
- Media queries for 480px, 768px, 880px breakpoints
- Touch-friendly spacing and sizing
- Hamburger menu for mobile navigation

Interactive Elements:
- Hover effects on buttons and cards
- Smooth transitions and animations
- Scroll-based header changes

License:
This project is open source. Feel free to fork and use as a template for your own portfolio.

Contact:
- Email: ronrussellurtola@iskolarngbayan.pup.edu.ph
- Facebook: https://www.facebook.com/ronrussel.02/
- LinkedIn: https://www.linkedin.com/in/ron-urtola-8b864334b
- Instagram: https://www.instagram.com/russel_2ron/

---

Last Updated: November 2024
