# Amin Yahya — Professional Portfolio

Amin Yahya’s portfolio showcases his work in HR operations, HR technology and shared services. It brings together his career history and practical examples of how he has improved onboarding, automated reporting and strengthened HR data quality.

## Website features

- Explore a career timeline with expandable responsibilities for five employers.
- Filter 19 case studies by category and explore the business challenge, Amin’s contribution, the solution and the impact of each project.
- Review professional skills, education and certifications.
- Download the CV as a PDF, print the portfolio or connect on LinkedIn.
- Switch between light and dark modes. The browser remembers the selected theme when local storage is available.

## Technology stack

- **HTML5** structures the page with semantic sections, headings and navigation.
- **CSS3** handles responsive layouts, colour themes, animations and print styles.
- **Vanilla JavaScript** powers filters, expandable content, achievement counters and navigation highlights.

The site runs without external libraries or a build step.

## Responsive design and accessibility

The project grid adapts from three columns on desktop to two on tablets and one on phones. On smaller screens, the portrait appears above the introduction.

Keyboard users can skip directly to the main content and follow visible focus indicators. Expandable controls communicate their state to screen readers. The site respects reduced-motion preferences, and all employment responsibilities and case studies remain readable with JavaScript disabled.

## Run locally

1. Clone the repository or download and extract the ZIP archive.
2. Open a terminal in the folder containing `index.html`.
3. With Python 3 installed, start a local web server.

   ```sh
   python3 -m http.server 8000 --bind 127.0.0.1
   ```

4. Open [the portfolio](http://127.0.0.1:8000/) in your browser.

Press **Ctrl+C** in the terminal to stop the server.

## Copyright

© 2026 Amin Yahya. The personal content, portrait and CV in this repository are not licensed for reuse. Please obtain written permission from Amin Yahya before copying, adapting or redistributing these materials.
