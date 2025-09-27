# Resume Generator

A simple, responsive **Resume / CV Generator** built with **HTML**, **CSS**, and **JavaScript**. Users can fill a form on the page and instantly generate a nicely formatted resume which can be previewed and exported (print or save as PDF).

---

## Demo

Open `index.html` in any modern browser and start filling out the form. Use the **Preview** button to see the formatted resume and the **Download / Print** button to save as PDF.

---

## Features

* Live form-based input for personal details, education, experience, skills, and projects.
* Instant preview of the formatted resume/CV.
* Print-friendly layout (use browser print to export to PDF).
* Responsive design that works on desktop and mobile.
* Easy-to-edit templates and styles (single CSS file).

---

## Tech stack

* HTML5
* CSS3 (flexbox/grid; print styles included)
* Vanilla JavaScript (ES6)

---

## Getting started (local)

1. Clone or download the project files.
2. Ensure the following files are present:

   * `index.html` — main page with the form and preview area
   * `css/style.css` — styling for form and resume
   * `js/app.js` — JavaScript handling form input, preview, and export
3. Open `index.html` in your browser (double click or `Open with` -> your browser).

No build tools or server required for the basic version.

---

## Usage

1. Fill in your details in the form (Name, Title, Contact, Summary).
2. Add multiple Education / Experience / Projects entries using the `Add` buttons.
3. Click **Preview** to render the resume on the right (or below on mobile).
4. When satisfied, use **Print / Download** (Ctrl+P or browser print dialog) to save as PDF.

---

## File structure (suggested)

```
resume-generator/
├─ index.html
├─ css/
│  └─ style.css
├─ js/
│  └─ app.js
├─ assets/
│  ├─ avatar.png
│  └─ fonts/
└─ README.md
```

---

## Customization tips

* **Colors & fonts:** Edit `css/style.css` variables at the top to change theme colors and fonts.
* **Sections:** Add or remove sections by editing `index.html` and corresponding `app.js` logic for adding/removing entries.
* **Print layout:** Tweak `@media print` rules in `style.css` for better PDF output (margins, page-breaks).
* **Export improvement:** Integrate libraries like `html2pdf.js` if you want a one-click PDF export without relying on the browser print dialog.

---

## Accessibility

* Use semantic HTML (headings, lists, labels) so screen readers can navigate the resume.
* Ensure contrast and font sizes are readable. Consider keyboard focus styles for form inputs.

---

## Contributing

Feel free to open issues or submit pull requests. Suggestions:

* Add multiple template themes and a theme switcher.
* Add JSON import/export of resume data.
* Add cloud save (e.g., using localStorage or backend storage).

---

## License

This project is provided under the MIT License — see `LICENSE` for details.

---

## Author

Your Name — replace with your name/email in the HTML footer.

---

If you want, I can also:

* Generate starter `index.html`, `style.css`, and `app.js` files.
* Add a second template (modern/minimal) and instructions to switch templates.
* Provide a one-click export example using `html2pdf`.

Tell me which extras you want and I will add them directly to the project files.

