# Temperature Converter — Interactive Web Tool

Single-page utility for converting between Celsius, Fahrenheit, and Kelvin.

## Overview

This file is a self-contained, interactive temperature conversion tool. Unlike the other two files, it includes real JavaScript logic: it validates user input, converts a value between Celsius, Fahrenheit, and Kelvin, and displays all three results at once, with error handling for invalid or physically impossible temperatures.

## Page Structure

- **Card Container:** A centered white card on a blue gradient background, containing the whole tool.
- **Input Field:** A text input for the temperature value, with an inline error message area beneath it.
- **Unit Selector:** A dropdown to choose the input unit — Celsius, Fahrenheit, or Kelvin.
- **Convert Button:** Triggers the conversion logic on click (or Enter key press).
- **Results Panel:** Three result rows (Celsius, Fahrenheit, Kelvin) that appear after a successful conversion, with the row matching the original input unit visually highlighted.
- **Warning Box:** A red alert box shown only when the entered value is physically impossible (below absolute zero).

## Conversion Logic

All input values are first normalized to Celsius using the `toCelsius()` function, then converted outward to Fahrenheit and Kelvin using the standard formulas (`F = C × 9/5 + 32`, `K = C + 273.15`). Results are rounded to two decimal places by `formatNum()`. The absolute zero constants (`-273.15°C`, `-459.67°F`, `0K`) are checked against the converted Celsius value, with a small epsilon (`1e-9`) to avoid floating-point rounding false positives.

## Input Validation

- A regular expression (`/^[+-]?\d*\.?\d+$/`) restricts accepted input to valid signed decimal numbers as the user types.
- An empty submission shows a "Please enter a temperature value" message only when the Convert button is pressed, not on every keystroke.
- Invalid (non-numeric) input highlights the field in red and shows an inline error message instead of running the conversion.
- Values below absolute zero are blocked with a clear explanatory warning rather than producing a nonsensical result.

## Visual Design

Uses a soft blue gradient backdrop, a light card with rounded corners and a drop shadow, and color-coded feedback states: sky blue for the primary button, red tones for errors/warnings, and a light blue highlight for the result row matching the input unit.

## Notable Implementation Details

- Pure vanilla JavaScript — no frameworks or external libraries.
- Real-time input listener re-validates on every keystroke, while the "required" error only fires on submit, avoiding premature error nagging.
- Enter-key support on the input field mirrors clicking the Convert button, improving usability.

## Minor Issues Spotted in the Code

- The button's `:hover` background color (`#c74002`, an orange/red) doesn't visually match its default sky-blue color (`#0ea5e9`), which may look like an inconsistency rather than an intentional accent.
- The focus border color (`#ed9910`, amber) similarly differs from the rest of the blue color scheme.

## Tech Stack Summary

| Aspect | Details |
|---|---|
| Languages | HTML5, CSS3 (embedded), JavaScript (embedded) |
| Units supported | Celsius, Fahrenheit, Kelvin |
| Validation | Regex numeric check + absolute-zero physical bound check |
| Interactivity | Full client-side logic: input listener, click and Enter-key handlers |
| Best suited for | A small standalone utility widget or embeddable converter tool |
