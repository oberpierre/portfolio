# Content Organization Strategy and Design Enhancements

## 1. Revised Strategy

### 1.1 Project Organization

- **Focus**: Showcase high-impact projects prominently.
- **Structure**: Utilize the `content/projects/` directory for discrete project pages.
- **Landing Page Approach**: Each project page must be designed as a strong, standalone landing page, especially optimized for visitors arriving directly from links within the CV or external applications. They should immediately convey value, context, and outcomes.

### 1.2 Tracking & Analytics (Data-Driven Applications)

- **Objective**: Understand visitor flow, especially from specific applications or the CV.
- **Mechanism**:
  - **Query Parameters**: Use UTM parameters or custom query parameters (e.g., `?source=cv`, `?source=app_xyz`) on links pointing to the portfolio from external sources.
  - **Plausible Analytics**: Leverage Plausible's custom event tracking or pageview filtering based on query parameters to segment traffic.
- **Implementation**: Ensure project front-matter supports defining specific tracking tags or campaign identifiers if needed to align with Plausible dashboards.

### 1.3 Homepage Layout

- **Introduction**: Craft a professional, yet personalized and engaging introduction. It should quickly communicate core expertise and value proposition.
- **Featured Projects**: Prominently display a "Featured Projects" section (using Hugo/Blowfish capabilities to pin or feature specific content) immediately following the introduction to draw attention to top work.

### 1.4 CV Integration

- **Omit Direct Integration**: The CV will **NOT** be integrated directly into the site content.
- **Relationship**: The portfolio site serves as a rich, interactive companion to the static CV, providing depth, visual evidence, and context that a traditional CV cannot accommodate.

---

## 2. Design Enhancements

### 2.1 Background & Heroes

- **Animation**: Implement a subtle background animation to add dynamism without being distracting.
  - **Selection**: Use `bubbles.svg` or `fireflies.svg` from the Blowfish theme assets.
- **Configuration**: Set `heroStyle = "background"` in the theme configuration for the homepage to ensure the hero section utilizes the animated background effectively.

### 2.2 Personalization

- **Color Scheme**: Move away from the default minimal palettes. Select a cohesive, modern color scheme (e.g., "blue" or a custom-defined palette in `params.toml`) that reflects a professional yet creative identity.
- **Typography**: Update the font choices to something more distinctive than the standard sans-serif, perhaps pairing a strong sans-serif for headings (e.g., Inter or Roboto) with a highly readable serif or tailored sans-serif for body text, configured via the Blowfish theme settings.

### 2.3 Navigation

- **Menu Structure**: Keep the primary navigation clean and focused.
- **`menus.en.toml` Configuration**: Include at minimum:
  - `Projects` (linking to the `/projects/` section)
  - `About` (linking to an `/about/` page or the homepage anchor)

---

## 3. Proposed Project Front-Matter Structure

To support the strategy above, especially tracking and high-impact presentation, the front-matter for items in `content/projects/` should look like this:

```yaml
---
title: "Project Name"
date: 2023-10-27
draft: false
description: "A concise, compelling summary of the project's value and outcome."
summary: "Short summary for list views."

# Organization & Display
tags: ["React", "Analytics", "Data Visualization"]
categories: ["Web Applications"]
featured: true # Set to true to showcase on the homepage
weight: 10 # For ordering featured projects

# Visuals
showHero: true
heroStyle: "background" # Or "basic", "thumb" depending on the project's hero image

# External Links (Crucial for an application portfolio)
externalUrl: "https://demo.example.com/app"
github: "https://github.com/username/project"


# Note: Campaign and Application tracking should be handled via Plausible's UTM parameters
# in the URLs used to share this project (e.g., ?utm_source=cv&utm_campaign=q4),
# rather than hardcoding them in the front-matter, avoiding the need for redeployments.
---
```
