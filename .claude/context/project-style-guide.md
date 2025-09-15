---
created: 2025-09-15T21:03:52Z
last_updated: 2025-09-15T21:03:52Z
version: 1.0
author: Claude Code PM System
---

# Project Style Guide

## Coding Standards

### Language Constraints
- **JavaScript Only**: ES6+ features allowed, no TypeScript
- **CSS Only**: Pure CSS, no preprocessors (SASS, LESS)
- **HTML5**: Semantic markup with embedded CSS and JavaScript
- **No External Libraries**: Vanilla web technologies only

### File Structure
- **Single File**: All code embedded in one HTML file
- **Embedded CSS**: `<style>` tags within HTML `<head>`
- **Embedded JavaScript**: `<script>` tags before closing `</body>`
- **No External Resources**: Self-contained implementation

## Naming Conventions

### JavaScript
```javascript
// Variables and functions: camelCase
const currentTime = new Date();
function updateAnalogClock() { }

// Constants: UPPER_SNAKE_CASE
const CLOCK_RADIUS = 150;
const API_ENDPOINT = 'https://www.googleapis.com/calendar/v3';

// Classes (if needed): PascalCase
class ClockRenderer { }

// DOM element IDs: kebab-case
document.getElementById('analog-clock');
document.getElementById('digital-display');
```

### CSS
```css
/* Classes: kebab-case */
.analog-clock { }
.digital-display { }
.calendar-panel { }

/* IDs: kebab-case */
#main-container { }
#clock-section { }

/* CSS Custom Properties: kebab-case with -- prefix */
:root {
  --primary-color: #333;
  --clock-size: 300px;
}
```

### HTML
```html
<!-- IDs and classes: kebab-case -->
<div id="main-container" class="dashboard-layout">
<canvas id="analog-clock" class="clock-display"></canvas>
<div id="digital-display" class="time-text"></div>
```

## Code Style Preferences

### JavaScript Style
```javascript
// Use const/let, not var
const clockCanvas = document.getElementById('analog-clock');
let currentAngle = 0;

// Arrow functions for short operations
const formatTime = (date) => date.toLocaleTimeString();

// Template literals for string formatting
const timeString = `${hours}:${minutes} ${period}`;

// Object destructuring when appropriate
const { hours, minutes, seconds } = getTimeComponents();

// Async/await for API calls
async function fetchCalendarEvents() {
  try {
    const response = await fetch(apiUrl);
    const data = await response.json();
    return data.items;
  } catch (error) {
    console.error('Calendar API error:', error);
    return [];
  }
}
```

### CSS Style
```css
/* Mobile-first responsive design */
.clock-container {
  width: 100%;
  max-width: 400px;
}

/* Logical properties when appropriate */
.calendar-panel {
  margin-inline: 1rem;
  padding-block: 0.5rem;
}

/* CSS Grid for layout */
.dashboard-layout {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 2rem;
}

/* Custom properties for consistency */
:root {
  --font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  --border-radius: 8px;
  --transition-duration: 0.3s;
}
```

## Design Patterns

### Module Organization
```javascript
// Namespace pattern for organization
const ClockApp = {
  analog: {
    canvas: null,
    context: null,
    init() { },
    render() { }
  },

  digital: {
    element: null,
    init() { },
    update() { }
  },

  calendar: {
    container: null,
    init() { },
    fetchEvents() { },
    render() { }
  }
};
```

### Error Handling
```javascript
// Graceful degradation pattern
function safeApiCall(apiFunction, fallback) {
  try {
    return apiFunction();
  } catch (error) {
    console.warn('API call failed, using fallback:', error);
    return fallback();
  }
}

// User-friendly error messages
function handleCalendarError(error) {
  const errorMessage = 'Calendar temporarily unavailable';
  document.getElementById('calendar-panel').innerHTML =
    `<p class="error-message">${errorMessage}</p>`;
}
```

## Comment Style

### JavaScript Comments
```javascript
/**
 * Renders the analog clock face with current time
 * Updates hour, minute, and second hands based on current Date
 */
function renderAnalogClock() {
  // Clear previous frame
  context.clearRect(0, 0, canvas.width, canvas.height);

  // Calculate hand positions
  const now = new Date();
  const seconds = now.getSeconds() * 6; // 6 degrees per second

  // Draw clock components
  drawClockFace();
  drawClockHands(now);
}

// Single-line comments for brief explanations
const DEGREES_PER_HOUR = 30; // 360° / 12 hours
```

### CSS Comments
```css
/* Component: Analog Clock */
.analog-clock {
  /* Positioning and sizing */
  width: var(--clock-size);
  height: var(--clock-size);

  /* Visual styling */
  border: 2px solid var(--border-color);
  border-radius: 50%;
}

/* Utility: Responsive text sizing */
.responsive-text {
  font-size: clamp(1rem, 2.5vw, 2rem); /* Min, preferred, max */
}
```

## Performance Guidelines

### DOM Manipulation
```javascript
// Batch DOM updates
function updateCalendarDisplay(events) {
  const fragment = document.createDocumentFragment();

  events.forEach(event => {
    const eventElement = createEventElement(event);
    fragment.appendChild(eventElement);
  });

  // Single DOM update
  calendarContainer.appendChild(fragment);
}

// Use requestAnimationFrame for animations
function animateClockHands() {
  // Update hand positions
  updateHandPositions();

  // Schedule next frame
  requestAnimationFrame(animateClockHands);
}
```

### Memory Management
```javascript
// Clean up intervals and listeners
function cleanup() {
  if (clockInterval) {
    clearInterval(clockInterval);
  }

  // Remove event listeners when appropriate
  window.removeEventListener('resize', handleResize);
}
```

## Accessibility Considerations

### HTML Structure
```html
<!-- Semantic HTML with proper ARIA labels -->
<main id="dashboard" role="main">
  <section aria-label="Time Display">
    <canvas id="analog-clock" aria-label="Analog clock showing current time"></canvas>
    <div id="digital-time" aria-live="polite">01:07 PM</div>
  </section>

  <section aria-label="Calendar Events">
    <h2>Upcoming Events</h2>
    <ul id="calendar-list" role="list">
      <!-- Calendar events -->
    </ul>
  </section>
</main>
```

### CSS Accessibility
```css
/* Respect user motion preferences */
@media (prefers-reduced-motion: reduce) {
  .clock-hand {
    transition: none;
  }
}

/* High contrast support */
@media (prefers-contrast: high) {
  .clock-face {
    border-width: 3px;
  }
}
```