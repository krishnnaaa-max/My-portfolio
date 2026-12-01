# Krishna Pilkanya | Personal Portfolio

A responsive, single-page personal portfolio website built with **HTML5**, **CSS3** and Font Awesome. It showcases my skills, learning journey, assignments and contact details as a first-year BCA student.

🔗 **Live Website:** `https://krishnnaaa-max.github.io/All-Assingments.-/`

---

## About

I'm **Krishna Pilkanya**, a first-year BCA student at **Dezyne École College, Ajmer**, learning to build modern, responsive websites. This project is my portfolio and also my HTML5 & CSS3 assignment project.

## Features

- Sticky navigation bar with smooth scrolling between sections
- Hero section with a wipe-in gradient name, HTML5 / CSS3 badges orbiting in circles and a dotted ring with a glowing orbiting dot
- Scrolling skills marquee
- About section with a sticky profile image and learning path
- Skills cards (HTML5, CSS3, JavaScript, Responsive Design, Flexbox & Grid, Git & GitHub)
- Assignment cards summarising key HTML & CSS projects, with a link to all assignments
- Contact section with quick links (call, WhatsApp, email, GitHub, LinkedIn) and a contact form
- Fully responsive layout (desktop, tablet and mobile breakpoints at 1024px, 860px and 560px)
- New animated SVG illustrations:
  - **Hero:** night sky with twinkling stars, floating moon, a laptop that types code line by line and code symbols drifting upward
  - **About:** HTML, CSS and JS blocks that grow into a staircase, a waving flag, a dashed climbing trail and rising sparkles
  - **Banner:** flowing aurora waves with floating bubbles, slowly zooming in and out
- Hover effects, transitions and keyframe animations throughout, with `prefers-reduced-motion` support

## Sections

| Section | Description |
|---|---|
| Home | Intro, college, role and call-to-action buttons |
| About | Who I am, my college and my learning path |
| Skills | Skill cards |
| Assignments | Six highlighted assignment projects |
| Contact | Contact details and a mail-to message form |

## Tech Stack

- **HTML5**: semantic structure
- **CSS3**: Flexbox, Grid concepts, custom properties (variables), media queries, animations and transitions
- **SVG**: hand-written animated illustrations (CSS keyframes inside the SVG files)
- **Font Awesome 7.3.1**: icons (CDN with local fallback)

## Project Structure

```
.
├── index.html      # Main page markup
├── style.css       # All styles, animations and responsive rules
├── img/            # Animated SVG illustrations
│   ├── bca-hero.svg
│   ├── bca-about.svg
│   └── bca-banner.svg
├── fontawesome-free-7.3.1-web/   # Local Font Awesome fallback
└── README.md
```

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://krishnnaaa-max.github.io/All-Assingments.-/
   ```
2. **Open the project folder**
   ```bash
   cd my-Portfolio
   ```
3. **Run it**: just open `index.html` in any modern browser. No build step or dependencies needed.

> Tip: use the VS Code **Live Server** extension for auto-reload while editing.

## Customisation

Colors and fonts are controlled by CSS variables at the top of `style.css`:

```css
:root {
    --paper: #F4F7FF;
    --ink: #0E1B4D;
    --cobalt: #1E40D8;
    --turquoise: #0E9F9A;
    --marigold: #FFB627;
}
```

Change these values to re-theme the whole site.

## Contact

- **Phone:** +91 9660278088
- **Email:** pilkanyakrishna@gmail.com
- **WhatsApp:** https://wa.me/919660278088
- **GitHub:** https://github.com/<krishnnaaa-max>
- **Location:** Ajmer, Rajasthan, India

## License

This project was created for educational purposes as part of the BCA curriculum. Feel free to use it as inspiration, but please don't present it as your own work.

---

© 2026 Krishna Pilkanya | Dezyne École College
