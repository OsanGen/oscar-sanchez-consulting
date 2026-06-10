# Oscar Sanchez - AI Web Design Consulting Website

A simple, minimalist single-page MVP landing page designed to acquire paid consultation appointments. This site is lightweight, mobile-responsive, supports automatic dark/light mode, and is optimized for free hosting on GitHub Pages.

## 📁 Project Structure

To launch your site, make sure you upload this folder containing the following items to GitHub:
- `index.html` - The core website file containing all sections and copy.
- `style.css` - The design system defining typography, colors, and layout rules.
- `assets/`
  - `oscar_headshot.png` - The professional headshot portrait image.

---

## 🚀 How to Publish to GitHub Pages

1. **Create a GitHub Repository**: Log in to your GitHub account and create a new public repository (e.g., `website`).
2. **Upload Files**: Push or upload these files (`index.html`, `style.css`, the `assets/` folder, and this `README.md`) directly to the root of your new repository.
3. **Enable GitHub Pages**:
   - Go to your repository **Settings** tab.
   - Click on **Pages** in the left sidebar menu.
   - Under *Build and deployment*, set the Source to **Deploy from a branch**.
   - Under *Branch*, select your primary branch (usually `main` or `master`) and set the folder to `/ (root)`.
   - Click **Save**.
4. **Launch**: In a few minutes, GitHub will publish your site and display the public URL (e.g., `https://your-github-username.github.io/repository-name/`).

---

## ✏️ How to Customize Your Links

Open [index.html](index.html) in any text editor and replace the placeholder text with your actual details:

### 1. Update Consultation Booking Links
Search for `https://calendly.com/your-username` in `index.html`. It appears in **three** places:
- **Hero Section button** (around Line 49): `<a href="https://calendly.com/your-username" ...>`
- **Contact Section button** (around Line 232): `<a href="https://calendly.com/your-username" ...>`
- **Footer CTA button** (around Line 253): `<a href="https://calendly.com/your-username" ...>`

Replace all three URLs with your Calendly link, TidyCal, or scheduling tool URL.

### 2. Update LinkedIn Connection Link
Search for `https://linkedin.com/in/your-username` in `index.html` (around Line 256):
- Replace it with your public LinkedIn profile link.

### 3. Update Contact Email Address
Search for `hello@oscarsanchez.com` in `index.html` (around Line 259) to replace the email link and text:
- Replace `href="mailto:hello@oscarsanchez.com"` with your actual business email.
- Replace the text `hello@oscarsanchez.com` with your readable email address.
