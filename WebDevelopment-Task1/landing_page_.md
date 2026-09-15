# Pulse — Fitness App Landing Page

Single-page marketing site for an AI-powered workout app.

## Overview

This file is a static marketing landing page for a fitness product called **Pulse**. It is built with plain HTML and embedded CSS (no JavaScript, no external frameworks) and is designed to introduce the product, highlight its features, showcase testimonials, and prompt visitors to sign up.

## Page Structure

- **Header / Navigation:** A sticky top bar with the "PULSE" logo and a nav menu linking to Features, Testimonials, and Contact.
- **Hero Section:** A large centered headline ("Your workout, rebuilt around your schedule"), a short supporting paragraph, and a prominent "Try Pulse Free" call-to-action button.
- **Features Section:** A three-column grid of cards, each with an emoji icon, a title, and a short description — covering AI workout plans, progress tracking, and schedule-based session rebuilding.
- **Testimonials Section:** A two-column grid of quote cards with a customer quote and author name.
- **Footer:** Logo mark plus social/contact links (Instagram, Twitter, Contact us).

## Visual Design

The design uses a light background with a fresh green accent color (`#4c8c4a`), rounded 16px cards, subtle borders, and a pill-shaped primary button with a hover lift animation. Typography relies on the system "Segoe UI" / Arial stack. A CSS custom-property (`:root`) block centralizes the color palette, making theme changes easy to manage from one place.

## Responsiveness

A single `@media (max-width: 768px)` breakpoint collapses the multi-column feature and testimonial grids into a single column, hides the desktop nav menu, and stacks the footer vertically for mobile screens.

## Notable Implementation Details

- Uses CSS Grid (`repeat(3, 1fr)` and `repeat(2, 1fr)`) for the feature and testimonial layouts.
- Uses `color-mix()` for a translucent header background with a `backdrop-filter` blur ("glassmorphism" effect).
- Anchor links (`#features`, `#testimonials`, `#footer`) enable smooth in-page navigation.
- No JavaScript is included — the page is purely presentational/static.

## Minor Issues Spotted in the Code

- A stray space exists in the class selector `nav a :hover` (should be `nav a:hover`) and in `.author { font-size: 0.9 rem; }` (should be `0.9rem`), which will prevent those specific rules from applying correctly.
- The Instagram, Twitter, and Contact footer links, as well as the CTA button, currently point to `#` placeholders rather than real destinations.

## Tech Stack Summary

| Aspect | Details |
|---|---|
| Languages | HTML5, CSS3 (embedded in `<style>`) |
| Framework | None — vanilla CSS with custom properties |
| Layout method | CSS Grid + Flexbox |
| Responsive breakpoint | 768px |
| Interactivity | None (no `<script>`); CSS-only hover/transition effects |
| Best suited for | A quick fitness/app product landing page or template starting point |
