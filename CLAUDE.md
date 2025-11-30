# CLAUDE.md - AI Assistant Guide for class_landing

## Project Overview

This is a **single-page landing website** for a Meta advertising class ("메타광고 3주 완성 클래스"). The project is designed for Korean-speaking business owners who want to learn Meta (Facebook/Instagram) advertising.

**Repository**: chrisbarrier2002-maker/class_landing
**Primary Language**: Korean (한국어)
**Tech Stack**: HTML5, Tailwind CSS (CDN), Vanilla JavaScript
**Deployment**: Static HTML (no build process required)

---

## Repository Structure

```
class_landing/
├── .git/                   # Git repository metadata
├── index.html              # Main and only HTML file (entire website)
└── CLAUDE.md              # This file - AI assistant guide
```

### Key Characteristics
- **Single-file architecture**: The entire website is contained in `index.html`
- **No dependencies**: Uses CDN for Tailwind CSS and Font Awesome
- **No build process**: Can be served directly by any web server
- **Static content**: No server-side processing required

---

## Technology Stack

### Core Technologies
1. **HTML5**: Semantic markup structure
2. **Tailwind CSS v3.x**: Utility-first CSS framework (loaded via CDN)
3. **Vanilla JavaScript**: Minimal scripting for scroll effects
4. **Font Awesome 6.4.0**: Icon library (CDN)
5. **Google Fonts**: Noto Sans KR for Korean typography

### External Resources
- Tailwind CSS: `https://cdn.tailwindcss.com`
- Font Awesome: `https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css`
- Google Fonts: Noto Sans KR (weights: 300, 400, 500, 700, 900)
- Background Image: Unsplash (Korean business team photo)

---

## Design System & Conventions

### Color Palette
The site uses a dual-brand color scheme representing Meta and Naver platforms:

**Primary Colors:**
- **Meta Blue**: `#0668E1` (class: `bg-meta`, `text-meta`, `border-meta`)
- **Naver Green**: `#03C75A` (class: `bg-naver`, `text-naver`, `border-naver`)

**Secondary Colors:**
- **Meta Dark**: `#00449e` (class: `bg-meta-dark`)
- **Naver Dark**: `#029f48` (class: `bg-naver-dark`)

**Usage Guidelines:**
- Meta Blue: Technology, digital advertising, primary CTAs
- Naver Green: Trust, action buttons, conversion elements
- Use hover states: `hover-bg-meta:hover`, `hover-bg-naver:hover`

### Typography
- **Font Family**: 'Noto Sans KR' (Korean optimized)
- **Headings**: font-black (900 weight) for impact
- **Body**: Regular (400) and Medium (500) weights
- **Tracking**: Use `tracking-tight` for large headlines

### Layout Patterns
1. **Container**: `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`
2. **Section Padding**: `py-20` or `py-24` for vertical spacing
3. **Grid System**: Responsive grids using `grid-cols-1 md:grid-cols-3`
4. **Cards**: White background with `rounded-xl shadow-md`

---

## Page Structure

The landing page follows a standard conversion-focused structure:

### 1. Header (GNB)
- **Location**: Lines 77-103
- **Features**: Fixed navigation, logo, menu links, CTA button
- **Behavior**: Sticky header with shadow on scroll
- **Important Link**: KakaoTalk inquiry button (`https://open.kakao.com/o/sow97mQh`)

### 2. Hero Section
- **Location**: Lines 105-150
- **Purpose**: Primary value proposition and headline
- **Elements**: Main headline, subheadline, 3 animated icon badges, scroll CTA
- **Animations**: Float animation with staggered delays

### 3. Curriculum Section (#curriculum)
- **Location**: Lines 152-219
- **Structure**: 3-week program broken into cards
- **Pattern**: Week 1 (Meta Blue) → Week 2 (Naver Green) → Week 3 (Meta Dark)
- **Hover Effects**: `hover-card` class for lift animation

### 4. Features Section (#features)
- **Location**: Lines 221-286
- **Grid**: 4 feature cards in alternating colors
- **Pattern**: Blue-Green-Dark Blue-Dark Green color rotation
- **Card Height**: Fixed at `h-80` for uniformity

### 5. Target Audience Section (#target)
- **Location**: Lines 288-338
- **Background**: Parallax fixed background image
- **Overlay**: Dark overlay (85% opacity) for text readability
- **Grid**: 4 target personas with hover effects

### 6. Contact Section (#contact)
- **Location**: Lines 340-364
- **CTA**: KakaoTalk inquiry button (primary conversion point)
- **Design**: Card-based layout with dark header

### 7. Footer
- **Location**: Lines 366-388
- **Colors**: Meta blue top bar, dark gray bottom bar
- **Content**: Final CTA, copyright, designer credit

### 8. Mobile Sticky CTA
- **Location**: Lines 390-398
- **Behavior**: Appears after 300px scroll on mobile devices only
- **Purpose**: Persistent conversion point for mobile users

---

## Interactive Features

### Scroll Behaviors
1. **Smooth Scrolling**: Enabled via CSS `scroll-behavior: smooth`
2. **Sticky CTA**: Shows/hides based on scroll position (>300px)
3. **Parallax Background**: Fixed background on target section

### Animations
1. **Float Animation**: Applied to hero icons with staggered delays
   ```css
   @keyframes float {
     0% { transform: translateY(0px); }
     50% { transform: translateY(-10px); }
     100% { transform: translateY(0px); }
   }
   ```

2. **Hover Effects**: Card lift on hover (`hover-card` class)
   - Transform: `translateY(-10px)`
   - Enhanced shadow on hover

### JavaScript Functionality
- **Single Script Block**: Lines 400-410
- **Purpose**: Toggle mobile sticky CTA based on scroll position
- **Event Listener**: Window scroll event monitoring

---

## Development Workflow

### Making Changes

#### Content Updates
1. **Text Changes**: Edit Korean text directly in HTML
2. **Links**: Update KakaoTalk links at lines 97, 357, 376, 397
3. **Images**: Replace Unsplash URL at line 290 if needed

#### Style Updates
1. **Custom CSS**: Located in `<style>` tag (lines 15-73)
2. **Tailwind Utilities**: Use directly in HTML classes
3. **Color Changes**: Update CSS custom classes (lines 25-42)

#### Layout Changes
1. **Sections**: Each section is clearly marked with comments
2. **Grid Modifications**: Adjust `grid-cols-*` classes
3. **Responsive**: Use Tailwind's responsive prefixes (sm:, md:, lg:)

### Testing Locally
```bash
# Serve the file using any static server
python3 -m http.server 8000
# OR
npx serve .
```

Then visit `http://localhost:8000` in a browser.

### Git Workflow
```bash
# Current branch
git branch  # claude/claude-md-miltdpmo5rtu3rz6-015gAex2nfKQFDMhQPXEh3n5

# Making changes
git add index.html
git commit -m "Update: description of changes"
git push -u origin claude/claude-md-miltdpmo5rtu3rz6-015gAex2nfKQFDMhQPXEh3n5
```

---

## AI Assistant Guidelines

### When Making Edits

1. **Always Read First**: Use the Read tool on index.html before making any changes
2. **Preserve Korean Content**: Do not translate Korean text unless explicitly requested
3. **Maintain Color Scheme**: Follow the Meta Blue / Naver Green pattern
4. **Test Responsive Design**: Consider mobile (`md:` prefix) when adding/modifying layouts
5. **Keep CDN Links**: Don't replace CDN resources with local files
6. **Preserve Spacing**: Match existing indentation (4 spaces)

### Common Tasks

#### Update Contact Link
The KakaoTalk link appears in 4 locations:
- Line 97: Header CTA button
- Line 357: Main contact section
- Line 376: Footer CTA
- Line 397: Mobile sticky CTA

Update all instances when changing the link.

#### Add New Section
1. Follow existing section pattern: `<section id="unique-id" class="py-20 bg-*">`
2. Include container: `<div class="max-w-7xl mx-auto px-4">`
3. Add title block with centered heading
4. Maintain alternating background colors (white/gray-50)

#### Modify Curriculum
Each week card follows this structure:
- Border-top color indicates week theme
- Badge with week number (WEEK 01, 02, 03)
- Large number watermark (background)
- Title, description, and checklist items

Maintain color consistency: Week 1 = Meta Blue, Week 2 = Naver Green, Week 3 = Meta Dark

#### Update Images
The background image (line 290) uses Unsplash with specific parameters:
```
?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80
```
When replacing, ensure the image:
- Is appropriate for Korean business context
- Has sufficient dark areas for white text overlay
- Is high resolution (w=1920)

### Content Guidelines

1. **Language**: All user-facing content is in Korean
2. **Tone**: Professional yet approachable, targeting small business owners
3. **Audience**: Korean business owners (사장님), small businesses (<10 employees)
4. **Value Prop**: Cost savings, independence from agencies, automation
5. **CTA**: Always emphasize scarcity ("단 3명 모집" - Only 3 spots)

### Code Quality Standards

1. **No Inline Styles**: Use Tailwind utilities or custom CSS classes
2. **Semantic HTML**: Use appropriate tags (`<section>`, `<nav>`, `<header>`, `<footer>`)
3. **Accessibility**: Maintain ARIA labels where present
4. **Performance**: Keep dependencies minimal (CDN only)
5. **Comments**: Preserve section markers (e.g., `<!-- 1. 헤더 (GNB) -->`)

### Things to Avoid

1. ❌ Don't add build tools (webpack, vite, etc.) - keep it simple
2. ❌ Don't remove CDN links and add local dependencies
3. ❌ Don't translate Korean content to English without request
4. ❌ Don't change the color scheme without explicit permission
5. ❌ Don't add unnecessary JavaScript frameworks
6. ❌ Don't break responsive design (test mobile views)
7. ❌ Don't remove accessibility features

---

## SEO & Meta Information

Current meta tags (lines 4-6):
- Character set: UTF-8
- Viewport: width=device-width, initial-scale=1.0
- Title: "메타광고 3주 완성 클래스"

**Enhancement Opportunities:**
- Add meta description
- Add Open Graph tags for social sharing
- Add favicon
- Add keywords meta tag

---

## Performance Considerations

### Current Performance Profile
- **File Size**: ~23KB (single HTML file)
- **External Resources**: 3 CDN calls (Tailwind, Font Awesome, Google Fonts)
- **Images**: 1 background image from Unsplash CDN
- **JavaScript**: Minimal (~10 lines of vanilla JS)

### Optimization Opportunities
1. Add `loading="lazy"` to background image if converted to `<img>` tag
2. Consider self-hosting fonts for better cache control
3. Add `preconnect` hints for CDN domains
4. Minimize custom CSS if possible

---

## Browser Compatibility

**Target Browsers:**
- Modern browsers with ES6+ support
- Chrome, Firefox, Safari, Edge (latest 2 versions)
- Mobile browsers: iOS Safari, Chrome Mobile

**CSS Features Used:**
- CSS Grid (curriculum, features sections)
- Flexbox (navigation, layout)
- Custom properties (via Tailwind)
- Transform & transition animations
- Backdrop filters (background overlay)

---

## Deployment

### Static Hosting Options
This site can be deployed to any static hosting service:

1. **GitHub Pages**: Enable in repo settings
2. **Netlify**: Drag & drop deploy
3. **Vercel**: Connect repo for auto-deploy
4. **Cloudflare Pages**: Git integration
5. **Any web server**: Simply upload index.html

### Deployment Checklist
- [ ] Verify all external links work (KakaoTalk URL)
- [ ] Test responsive design on mobile devices
- [ ] Check cross-browser compatibility
- [ ] Validate HTML markup
- [ ] Test scroll animations
- [ ] Verify CDN resources load correctly

---

## Maintenance Notes

### Regular Updates
1. **Content**: Update class schedule, pricing (if added)
2. **Links**: Verify KakaoTalk link remains active
3. **Images**: Check Unsplash link doesn't expire
4. **Dependencies**: Monitor CDN versions for breaking changes

### Monitoring
- Check for broken external resources (CDN downtime)
- Monitor contact form submissions (if added)
- Track KakaoTalk link clicks (if analytics added)

---

## Quick Reference

### File Locations
- **Main Content**: `/index.html` (entire site)
- **Custom Styles**: Lines 15-73 in `<style>` tag
- **JavaScript**: Lines 400-410 in `<script>` tag
- **Contact Links**: Lines 97, 357, 376, 397

### Color Classes
```css
.bg-meta { background-color: #0668E1; }     /* Meta Blue */
.bg-naver { background-color: #03C75A; }    /* Naver Green */
.bg-meta-dark { background-color: #00449e; }
.bg-naver-dark { background-color: #029f48; }
```

### Common Patterns
```html
<!-- Container -->
<div class="max-w-7xl mx-auto px-4">

<!-- Section -->
<section id="section-name" class="py-20 bg-gray-50">

<!-- Card -->
<div class="bg-white p-8 rounded-xl shadow-md hover-card">

<!-- Button CTA -->
<a href="#" class="bg-naver text-white px-5 py-2.5 rounded-full font-bold hover-bg-naver">
```

---

## Contact & Support

**Repository Owner**: chrisbarrier2002-maker
**Designer**: Chaepro (credited in footer)
**KakaoTalk**: https://open.kakao.com/o/sow97mQh

---

## Version History

- **Initial Commit** (a881b79): Base landing page with full curriculum and contact sections
- **Current Version**: Added CLAUDE.md documentation

---

*This documentation is maintained for AI assistants working with this codebase. Keep it updated when making structural changes to the project.*
