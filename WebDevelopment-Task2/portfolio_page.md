# Sabarish T — Web Developer Portfolio

Personal portfolio website with dark, glassmorphic styling.

## Overview

This file is a personal portfolio website for **Sabarish T**, a web developer. It presents an about section, technical skills, a featured project, and contact details, styled with a modern dark theme, gradient accents, and glass-like translucent cards. It uses Google Fonts (Plus Jakarta Sans) and the Lucide icon library via a CDN script.

## Page Structure

- **Header / Navigation:** A fixed, blurred navigation bar with a gradient-text logo and links to About, Skills, Projects, and Contact.
- **Hero Section:** Full-height intro with an "Open to opportunities" badge, a large heading with a gradient-highlighted name, a short bio, and a circular avatar with a placeholder initials badge and glowing gradient backdrop.
- **About Section:** A single translucent "glass" card describing the developer's background and interests.
- **Skills Section:** A responsive auto-fit grid of skill cards (HTML5, CSS3, Bootstrap, JavaScript), each paired with a Lucide icon.
- **Projects Section:** A card layout showcasing a featured project ("Responsive Landing Page") with a description and a "Source Code" link to GitHub.
- **Contact Section:** A card listing clickable contact rows for email, phone, GitHub, and LinkedIn, each with an icon and hover slide-in animation.

## Visual Design

The theme is dark (near-black background, `#090d16`) with two soft radial gradient glows in the corners for depth. An accent gradient (indigo → purple → pink) is reused across the logo, badges, and headline text via `background-clip: text`. Cards use semi-transparent backgrounds with `backdrop-filter` blur, soft borders, and hover states that lift or shift the element and change border color — a cohesive "glassmorphism" aesthetic.

## Responsiveness

A `max-width: 768px` media query switches the hero to a stacked, centered column-reverse layout, shrinks the heading and avatar, and tightens the nav link spacing for smaller screens.

## Notable Implementation Details

- Lucide icons are rendered client-side by calling `lucide.createIcons()` after the DOM loads.
- CSS custom properties in `:root` centralize colors, radii, fonts, and the shared transition timing function.
- Skill and skill grids use CSS Grid with `auto-fit` / `minmax()` for automatic responsive column counts without extra media queries.
- Several fields are left as clearly-labeled placeholders in HTML comments (profile photo, phone number formatting, extra project links) for the owner to fill in.

## Minor Issues Spotted in the Code

- The `tel:` link value `+91 6238619890` contains a space, which isn't valid in a `tel:` URI and may not dial correctly on all devices.
- Only one project card is present even though the section is styled as a multi-project grid — more entries could be added to fill it out.

## Tech Stack Summary

| Aspect | Details |
|---|---|
| Languages | HTML5, CSS3 (embedded), JavaScript (icon init only) |
| External resources | Google Fonts (Plus Jakarta Sans), Lucide Icons CDN |
| Layout method | Flexbox + CSS Grid (auto-fit) |
| Responsive breakpoint | 768px |
| Interactivity | Smooth scroll, hover animations, one JS call for icons |
| Best suited for | A personal developer portfolio / resume site |
