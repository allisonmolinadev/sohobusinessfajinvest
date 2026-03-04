# SoHo Business - Premium Corporate Website Specification

## 1. Project Overview
- **Project Name**: SoHo Business Website
- **Type**: Institutional corporate presentation website
- **Core Functionality**: Present SoHo Business as a premium corporate address for businesses in São José do Rio Preto, Brazil
- **Target Users**: Entrepreneurs, professionals, and companies seeking premium office space

## 2. Visual & Rendering Specification

### Design Philosophy
- Inspired by Apple, Tesla, and contemporary corporate architecture websites
- Premium, minimal, tech-oriented, urban, elegant aesthetic
- Strong visual hierarchy with large, well-spaced typography

### Color Palette
- **Primary**: Black (#0D0D0D), White (#FFFFFF)
- **Secondary**: Light Gray (#F5F5F5), Dark Gray (#1A1A1A)
- **Accent**: Blue (#0066FF) - used sparingly for buttons, links, hover states

### Typography
- **Primary Font**: Inter (Google Fonts) - clean, modern sans-serif
- **Font Weights**: 300 (light), 400 (regular), 500 (medium), 600 (semibold), 700 (bold)
- **Hierarchy**:
  - Hero Title: 72px / 800 weight
  - Section Titles: 48px / 700 weight
  - Subtitles: 24px / 500 weight
  - Body: 16px / 400 weight
  - Small: 14px / 400 weight

### Layout Structure
- Full-width sections with alternating backgrounds
- Maximum content width: 1200px
- Generous whitespace (80px-120px section padding)
- 12-column grid system

## 3. Page Sections Specification

### 3.1 Navigation (Sticky)
- Fixed top position with backdrop blur
- Logo on left (text-based placeholder)
- Menu links: O Empreendimento, Localização, Galeria, Contato
- Transparent initially, solid background on scroll
- Height: 72px

### 3.2 Hero Section
- Full viewport height (100vh)
- Background: Dark overlay (rgba(0,0,0,0.6)) over building placeholder
- Content centered vertically
- Headline: "Um novo padrão para negócios."
- Subheadline: Short modern text
- NO CTA button in hero
- Subtle parallax effect on scroll

### 3.3 The Concept Section
- White background
- Generous vertical spacing (120px)
- Short aspirational text about architectural presence, corporate identity, vision
- Minimalist centered layout
- Max-width: 800px

### 3.4 Strategic Location Section
- Light gray background
- Title: "Localização Estratégica"
- Three columns: business axis, convenience, valuation
- Embedded Google Maps iframe (Iguatemi, São José do Rio Preto)
- Clean integration with layout

### 3.5 Differentials Section
- White background
- 4 cards in responsive grid
- Topics: Contemporary Architecture, Corporate Address, Flexible Spaces, Urban Presence
- Line icons for each (using SVG)
- Subtle hover effect (lift + shadow)
- Minimal text

### 3.6 Image Gallery Section
- Dark background section
- Modern grid layout
- 2 facade images + 4 interior images (placeholders)
- Lightbox modal on click
- Smooth transition animations
- JavaScript-powered gallery

### 3.7 Space Flexibility Section
- Dark background (black)
- White text
- Discuss flexible layout, adaptable spaces, multiple possibilities
- Avoid dimensions or floor plans
- Centered content with max-width

### 3.8 Ideal Profile Section
- White background
- Title: "Para quem é o SoHo Business"
- Target audience: entrepreneurs, professionals, companies valuing location and image
- Elegant column layout

### 3.9 Final CTA Section
- Light gray background
- Button: "ANTECIPE-SE"
- Form below: name, email, phone (minimal fields)
- WhatsApp contact button
- Clean, non-aggressive tone

### 3.10 Footer
- Dark background
- Logo placeholder "SoHo Business"
- Text: "Uma marca FAJ Invest"
- Simple contact info
- Corporate minimalist style

## 4. Interaction Specification

### Animations
- Smooth scroll for navigation links
- Scroll-triggered fade-in animations for sections
- Subtle parallax on hero background
- Card hover: translateY(-8px) + box-shadow
- Button hover: background color shift + subtle scale
- Image hover: subtle scale(1.03)
- Lightbox: fade-in with backdrop blur

### Responsive Breakpoints
- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: < 768px

### Mobile Adaptations
- Hamburger menu for navigation
- Single column layouts
- Reduced font sizes
- Touch-friendly interactions

## 5. Technical Implementation

### Files
- `index.html` - Single page HTML with embedded CSS and JS
- Placeholder images from Unsplash (architecture/corporate)

### External Resources
- Google Fonts: Inter
- No external CSS frameworks (custom minimal CSS)
- Vanilla JavaScript for interactions

## 6. Acceptance Criteria

### Visual Checkpoints
- [ ] Premium, minimal aesthetic achieved
- [ ] Typography is large, well-spaced, visually strong
- [ ] Black/white/gray palette with blue accent
- [ ] Alternating section backgrounds
- [ ] No serif fonts used
- [ ] No emojis in content

### Functionality Checkpoints
- [ ] Smooth scroll navigation works
- [ ] Lightbox gallery opens/closes properly
- [ ] Form fields are present (no submission required)
- [ ] Map iframe displays correctly
- [ ] Responsive on all breakpoints
- [ ] Hover interactions are subtle and smooth
- [ ] Sticky navigation with scroll effect

### Content Checkpoints
- [ ] Institutional tone (not salesy)
- [ ] No long marketing texts
- [ ] No real estate sales language
- [ ] Professional corporate presentation

