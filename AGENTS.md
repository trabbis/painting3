# Master Paint Service

Master Paint Service is a one-page marketing site for an interior and exterior house painting company. It uses plain HTML, CSS, and JavaScript with Vite 5.

## Development

- Use Node.js 18 or newer. Run `npm install` if dependencies are missing.
- Run `npm run dev` to start the local server at http://localhost:5173.
- Run `npm run build` to check the production build. Vite writes the deployable site to `dist/`.
- Run `npm run preview` after building to inspect the production build locally.

## Project conventions

- Keep page content in `index.html`. When changing a section ID, update any navigation links that point to it.
- Keep styling in `src/style.css`. When adding or changing a color token, check the default, system dark, and explicit dark theme definitions.
- `src/main.js` handles the mobile menu, footer year, and estimate form.
- Preserve the estimate form's Netlify integration, including `name="estimate"`, `data-netlify="true"`, the `company` honeypot, and the hidden `form-name` input. Keep submission field names stable because they appear in the Netlify dashboard.
- The estimate form requires a name and phone number and validates email when provided. The Vite development server simulates submission. The production build sends URL-encoded form data to `/` for Netlify Forms.
- Keep sample projects and reviews clearly identified as placeholders. Before publishing, replace sample photos, reviews, contact details, service area, hours, and unsupported business claims. When updating the phone number, check the `tel:` links and the form error message in `src/main.js`.
