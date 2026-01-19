# Quick Customization Checklist

## Essential Updates (Do These First!)

### 1. Personal Information
- [ ] Update hero section name (line 62 in index.html)
- [ ] Update email address in contact section
- [ ] Update phone number in contact section
- [ ] Update location (currently "Kurnool, India")
- [ ] Update social media links (GitHub, LinkedIn, etc.)

### 2. About Section
- [ ] Update "Who I Am" description
- [ ] Update education college name
- [ ] Update degree and specialization
- [ ] Update CGPA and duration
- [ ] Update skills description
- [ ] Update all 6 about cards content

### 3. Projects Section
- [ ] Add your first project title
- [ ] Add project description
- [ ] Update technology stack
- [ ] Replace project image URL
- [ ] Add/remove project cards as needed
- [ ] Update project links

### 4. Skills Section
- [ ] Update skill tags in "Languages & Core"
- [ ] Update skill tags in "Full Stack Development"
- [ ] Update skill tags in "DevOps & Deployment"
- [ ] Update skill tags in "AI & Machine Learning"
- [ ] Add/remove categories as needed

### 5. Experience Section
- [ ] Update job titles
- [ ] Update company names
- [ ] Update dates
- [ ] Update descriptions
- [ ] Update skills tags

### 6. Certifications Section
- [ ] Add all your certifications
- [ ] Update issuing organizations
- [ ] Update dates if available

### 7. Contact Information
- [ ] Update email
- [ ] Update phone
- [ ] Verify all social links
- [ ] Add contact form backend (optional)

---

## Design Customization

### Change Brand Colors
In `styles.css`, update the CSS variables (lines 1-10):

```css
--primary-color: #6366f1;      /* Change this to your brand color */
--secondary-color: #ec4899;    /* Change this to your accent color */
--accent-color: #f59e0b;       /* Change this to your secondary accent */
```

**Popular Color Combinations:**
- Blue/Purple: #6366f1, #8b5cf6
- Green/Teal: #10b981, #14b8a6
- Red/Orange: #ef4444, #f59e0b
- Pink/Purple: #ec4899, #a855f7

### Change Fonts
Search for "font-family" in styles.css and update to any Google Font or system font.

### Adjust Layout Spacing
Look for `padding` and `margin` values in styles.css to adjust spacing.

---

## Important URLs to Update

```html
<!-- Replace these in index.html -->

<!-- Email -->
href="mailto:YOUR_EMAIL@gmail.com"

<!-- Phone -->
href="tel:+91XXXXXXXXXX"

<!-- GitHub -->
<a href="https://github.com/YOUR_USERNAME">

<!-- LinkedIn -->
<a href="https://linkedin.com/in/YOUR_PROFILE">

<!-- Project images (placeholders) -->
<img src="https://your-image-url.com/image.jpg">

<!-- Resume download (if needed) -->
<a href="path/to/your/resume.pdf" download>
```

---

## Section-by-Section Customization

### Hero Section
**File:** index.html, Lines 50-75
- Main headline
- Subtitle/title
- Description
- CTA buttons

### Stats
**File:** index.html, Lines 77-95
- CGPA
- Number of projects
- Number of certifications
- Number of skills

### About Cards
**File:** index.html, Lines 100-185
- 6 cards with your information
- Update each card's heading and content

### Skills Grid
**File:** index.html, Lines 189-243
- 4 skill categories
- Add/remove skill tags

### Projects
**File:** index.html, Lines 247-330
- 3 project cards (add/remove as needed)
- Project title, description, tech stack
- Project images and links

### Experience Timeline
**File:** index.html, Lines 334-410
- Experience/learning entries
- Dates, company, description, skills

### Certifications
**File:** index.html, Lines 414-455
- 5 certification cards
- Add/remove as needed

### Contact Form
**File:** index.html, Lines 459-530
- Form fields
- Contact details
- Social links

---

## Testing Checklist

After making changes:
- [ ] All links work correctly
- [ ] Images load properly
- [ ] Text is readable and well-formatted
- [ ] Responsive design works on mobile
- [ ] Contact form submits (or shows appropriate message)
- [ ] All social links are correct
- [ ] No broken links or 404 errors
- [ ] Page loads quickly
- [ ] Navigation menu works smoothly

---

## Deployment Checklist

Before going live:
- [ ] All personal information is accurate
- [ ] All images are loading correctly
- [ ] All external links work
- [ ] Tested on multiple browsers
- [ ] Tested on mobile devices
- [ ] Contact form is functional
- [ ] SEO meta tags are updated
- [ ] GA tracking code added (optional)
- [ ] Domain name set up (if using custom domain)

---

## Common Customizations

### Add New Project
```html
<div class="project-card">
    <div class="project-image">
        <img src="YOUR_IMAGE_URL" alt="Project Name">
    </div>
    <div class="project-details">
        <h3>Your Project Title</h3>
        <p>Project description...</p>
        <div class="project-tech">
            <span>Tech1</span>
            <span>Tech2</span>
        </div>
        <a href="#" class="project-link">View Project <i class="fas fa-arrow-right"></i></a>
    </div>
</div>
```

### Change Primary Color
1. Open styles.css
2. Find `--primary-color: #6366f1;` (line 3)
3. Replace with your color (e.g., `--primary-color: #3b82f6;`)

### Update Navigation Links
Edit the nav-menu section in index.html to add/remove menu items.

---

## Quick Reference - File Purposes

| File | Purpose |
|------|---------|
| index.html | Structure and content |
| styles.css | All styling and responsive design |
| script.js | Interactivity and animations |
| README.md | Documentation |

---

## Need More Help?

1. Check the README.md for detailed explanations
2. Look at HTML comments in the code
3. Use browser DevTools (F12) to inspect elements
4. Test changes in a local environment first
5. Use browser console to check for errors

---

**Your portfolio is ready to customize! Start with the essential updates above, then fine-tune the design to match your personal brand. Good luck!** 🎉
