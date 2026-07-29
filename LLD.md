# Low-Level Design (LLD)

## 1. Purpose
This document defines the implementation details of the professional profile website. It describes the structure of the HTML document, styling approach, section composition, responsive rules, and content-maintenance guidelines.

## 2. File Structure
```text
professional-profile/
├── index.html        # Main single-page website source file
├── README.md         # Project overview and usage
├── HLD.md            # High-level architecture and design
└── LLD.md            # Detailed implementation design
```

## 3. Implementation Approach
The website is implemented as a single HTML file containing:
- semantic page structure in the body
- inline CSS for all styles
- links and content blocks for sections

## 4. Detailed Page Structure
### 4.1 Document Head
The head section includes:
- meta charset declaration
- viewport meta tag for responsiveness
- page title
- Google Fonts preconnect and stylesheet links
- embedded CSS styles

### 4.2 Body Layout
The body is composed of the following main blocks:
1. Navigation bar
2. Hero header
3. About section
4. Skills section
5. Experience section
6. Projects section
7. Achievements section
8. Education section
9. Contact section
10. Footer

## 5. Section-Level Design
### 5.1 Navigation
Implemented with:
- a sticky positioned nav container
- logo block on the left
- nav links grouped in the middle
- call-to-action button on the right

### 5.2 Hero Section
Contains:
- eyebrow label
- main heading with name
- role description
- professional summary paragraph
- contact and GitHub call-to-action buttons
- metadata line with location, availability, and phone
- decorative visual orb with animated rings

### 5.3 About Section
Organized into two columns:
- text narrative about professional background
- statistics stack with key business metrics

### 5.4 Skills Section
Uses a card-based grid. Each card contains:
- title heading
- grouped badges/tags for related technologies

### 5.5 Experience Timeline
Built with a vertical timeline layout:
- left-side date column
- center line with a dot marker
- right-side content card for each role

### 5.6 Projects Section
Uses a responsive grid of project cards. Each card includes:
- project title
- role label
- stack tags
- problem statement
- solution summary
- impact badge

### 5.7 Achievements Section
Uses a vertical list of achievement rows with a dot marker and descriptive text.

### 5.8 Education Section
Uses a two-card grid:
- education details
- certifications and learning items

### 5.9 Contact Section
Displays contact actions in a centered layout with buttons for:
- email
- GitHub
- LinkedIn
- phone

## 6. Styling System
### 6.1 CSS Variables
The stylesheet uses CSS custom properties to define:
- color palette
- font families
- spacing scale
- content width and section gaps

### 6.2 Color Theme
The layout uses a dark color system with accent tones such as:
- warm gold for highlights
- blue tones for supporting elements
- green for success and impact indicators
- white for primary text

### 6.3 Typography
Typography is defined using:
- Space Grotesk for headings and brand-heavy text
- Inter for general body copy
- JetBrains Mono for technical metadata and labels

### 6.4 Layout Classes
Common layout classes include:
- wrap for page container constraints
- hero-grid for two-column hero arrangement
- about-grid for about section layout
- skills-grid for skill cards
- project-grid for project cards
- edu-grid for education cards

## 7. Responsive Design Details
### Breakpoint 900px
At this breakpoint:
- hero layout becomes a single column
- project cards become one column
- education cards become one column
- navigation links are hidden

### Breakpoint 640px
At this breakpoint:
- skill cards use a single-column layout
- timeline date labels are hidden
- page padding is reduced
- hero heading scales down for smaller screens

## 8. Interaction Design
### Smooth Scrolling
The page uses smooth scrolling for anchor navigation.

### Hover States
Buttons and links include transitions for a polished interactive feel.

### Focus States
Visible focus outlines are applied to links and buttons for accessibility.

## 9. Accessibility Design Notes
- Semantic tags such as nav, header, section, footer are used
- Heading hierarchy progresses logically from h1 to h3
- Text contrast is designed to remain readable on a dark background
- Keyboard focus states are clearly visible

## 10. Content Data Model
The content is embedded directly in the HTML. Each section uses a defined content structure:
- hero summary text
- short role and availability text
- metrics and achievements
- cards for skills and projects
- timeline entries with date, organization, and bullet points

## 11. External Dependencies
- Google Fonts API for typography
- External links for social profiles and contact methods

## 12. Maintenance Guidelines
### Updating Personal Information
Edit the visible text directly in the HTML file:
- name and title in the hero section
- summary sentences in the about section
- experience bullet points
- project descriptions
- contact links

### Updating the Visual Theme
Modify the CSS variables in the root block to change colors, spacing, and typography.

### Adding New Content Sections
Add a new section element with a matching id and style class to maintain layout consistency.

## 13. Validation Checklist
Before publishing, verify that:
- all links open correctly
- the page displays correctly on desktop and mobile
- navigation works with smooth scrolling
- text remains legible and accessible
- the contact actions are correct
- the page loads quickly with the current lightweight assets

## 14. Summary
The implementation is intentionally simple and static. It combines semantic HTML, embedded CSS, and a structured content layout to create a professional, modern, and easily maintainable portfolio website.
