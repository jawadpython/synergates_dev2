# Image Directory Structure

This directory contains all images organized by page for easy management and replacement.

## Folder Structure

```
images/
├── index/          # Homepage images
├── about/          # About page images
├── contact/        # Contact page images
├── solutions/      # Solutions page images
├── industries/     # Industries page images
├── projects/       # Projects page images
└── common/         # Shared images (logos, icons, etc.)
```

## Image Files by Page

### index/ (Homepage)
- `hero-background.jpg` - Hero section background image
- `company-intro.jpg` - Company introduction section image
- `enterprise-security.jpg` - Enterprise Security solution card image
- `network-infrastructure.jpg` - Network Infrastructure solution card image
- `cloud-solutions.jpg` - Cloud Solutions card image

**Usage in HTML:**
- Hero section: `images/index/hero-background.jpg`
- Company intro: `images/index/company-intro.jpg`
- Solution cards: `images/index/enterprise-security.jpg`, etc.

### about/ (About Page)
- `office-building.jpg` - Office building image for company overview
- `team-collaboration.jpg` - Team collaboration image

**Usage in HTML:**
- Company overview: `images/about/office-building.jpg`
- Team section: `images/about/team-collaboration.jpg`

### contact/ (Contact Page)
- `contact-office.jpg` - Contact office image

**Usage in HTML:**
- Contact section: `images/contact/contact-office.jpg`

### solutions/ (Solutions Page)
- `security-solution.jpg` - Security solution image
- `network-solution.jpg` - Network solution image
- `cloud-solution.jpg` - Cloud solution image

**Usage in HTML:**
- Solution cards: `images/solutions/security-solution.jpg`, etc.

### industries/ (Industries Page)
- `enterprise-industry.jpg` - Enterprise industry image
- `retail-industry.jpg` - Retail industry image
- `manufacturing-industry.jpg` - Manufacturing industry image

**Usage in HTML:**
- Industry cards: `images/industries/enterprise-industry.jpg`, etc.

### projects/ (Projects Page)
- `airport-security.jpg` - Airport security project image
- `hotel-resort.jpg` - Hotel/resort project image
- `hospital-medical.jpg` - Hospital/medical project image
- `retail-store.jpg` - Retail store project image
- `manufacturing-facility.jpg` - Manufacturing facility project image
- `school-education.jpg` - School/education project image
- `bank-financial.jpg` - Bank/financial project image
- `government-building.jpg` - Government building project image

**Usage in HTML:**
- Project cards: `images/projects/airport-security.jpg`, etc.

### common/ (Shared Images)
Currently empty. Use this folder for:
- Logo files
- Favicon
- Icons used across multiple pages
- Background patterns

## Image Specifications

All images are optimized for web use:
- Format: JPEG
- Quality: 80% (optimized for web)
- Dimensions: Vary by usage (see individual files)
- Max width: 1920px for hero images, 800px for cards

## Replacing Images

To replace an image:

1. **Identify the page** - Check which folder contains the image
2. **Find the image file** - Locate the specific image file in the appropriate folder
3. **Replace the file** - Keep the same filename and format
4. **Update if needed** - If changing filename, update the HTML reference

### Example:
To replace the homepage hero image:
1. Go to `images/index/`
2. Replace `hero-background.jpg` with your new image (keep the same name)
3. Or update `index.html` if using a different filename

## Image Sources

Images are sourced from Unsplash (free stock photos):
- All images are free to use commercially
- No attribution required
- High-quality professional images

## Notes

- All images are stored locally in the project
- Image paths are relative to the HTML files
- Use descriptive filenames to identify image purpose
- Maintain consistent image dimensions for similar sections
