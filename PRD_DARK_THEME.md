# Feature PRD: Dark Theme Toggle

## Executive Summary
Add a dark theme toggle functionality to the Memory Game, allowing users to switch between light and dark color schemes. The preference will be persisted in local storage for a consistent user experience across sessions.

---

## 1. Feature Overview

### 1.1 Objective
Enable users to toggle between light and dark themes based on their visual preferences and environment (e.g., low-light settings), improving accessibility and user comfort.

### 1.2 Scope
- Add a toggle switch/button in the UI for theme switching
- Implement dark color scheme using CSS custom properties
- Persist user preference in local storage
- Respect system preference on first visit (optional enhancement)
- Ensure all UI elements are readable and accessible in both themes

### 1.3 Priority
High - Enhances user experience and accessibility

---

## 2. User Stories

### 2.1 Primary User Story
**As a** user playing the Memory Game  
**I want to** toggle between light and dark themes  
**So that** I can play comfortably in different lighting conditions

### 2.2 Secondary User Stories
- **As a** returning user, I want my theme preference saved so I don't have to change it every time I play
- **As a** user with light sensitivity, I want a dark mode to reduce eye strain
- **As a** a user on mobile, I want theme options to match my device's appearance preferences

---

## 3. Functional Requirements

### 3.1 Theme Toggle UI
- **Toggle Element**: Button or switch in the header/controls panel
  - Icon or text indicating current theme (e.g., "🌙 Dark" / "☀️ Light")
  - Clear visual indication of active theme
  - Accessible keyboard navigation (Tab, Enter/Space to toggle)
  - ARIA label for screen readers: "Toggle dark theme"

### 3.2 Light Theme (Current Default)
**Color Scheme:**
```css
--primary-color: #2196f3 (Blue)
--background-color: #f5f5f5 (Light gray)
--card-back: #1976d2 (Dark blue)
--card-front: #ffffff (White)
--text-color: #333333 (Dark gray)
--success-color: #4caf50 (Green)
```

### 3.3 Dark Theme
**New Color Variables:**
```css
--primary-color: #64b5f6 (Light blue)
--background-color: #121212 (Very dark)
--card-back: #1e1e2e (Dark slate)
--card-front: #2d2d44 (Dark gray)
--text-color: #e0e0e0 (Light gray)
--success-color: #66bb6a (Light green)
--border-color: #404040 (Dark border)
--shadow-color: rgba(0, 0, 0, 0.3) (Dark shadow)
```

### 3.4 Theme Application
- Dark theme applied to:
  - Body background
  - Text colors
  - Card elements (front and back)
  - Control panel background
  - Modal background and content
  - Buttons and interactive elements
  - All text contrast meets WCAG AA standards (minimum 4.5:1)

### 3.5 Preference Persistence
- **Storage**: Browser Local Storage
- **Key**: `theme-preference`
- **Values**: `light` or `dark`
- **Duration**: Persists indefinitely until user changes it

### 3.6 Initialization Logic
1. Check Local Storage for saved theme preference
2. If preference exists, apply it
3. If no preference exists:
   - Check system preference (optional): `window.matchMedia('(prefers-color-scheme: dark)')`
   - Default to light theme if no system preference detected
   - Save the applied theme to Local Storage

---

## 4. Non-Functional Requirements

### 4.1 Performance
- Theme toggle should apply instantly (< 100ms)
- No layout shifts when toggling theme
- No increased page load time
- CSS variables should be evaluated efficiently

### 4.2 Browser Compatibility
- Works on all modern browsers
- Fallback support for older browsers (solid colors instead of CSS variables)

### 4.3 Accessibility
- Keyboard accessible (Tab navigation, Enter/Space to activate)
- Screen reader compatible (ARIA labels)
- Sufficient color contrast (WCAG AA minimum)
- No flashing or animation that could trigger photosensitive epilepsy

### 4.4 Mobile Support
- Touch-friendly toggle button (minimum 44x44px)
- Theme persists across mobile browser sessions
- Respects mobile system preference if applicable

---

## 5. UI/UX Specifications

### 5.1 Toggle Button Placement
**Location**: Top-right of the header or controls panel
**Size**: 
- Desktop: 40x40px
- Mobile: 44x44px (accessibility minimum)

**Design Options**:
- **Option A**: Icon button with moon/sun emoji (🌙/☀️)
- **Option B**: Toggle switch component
- **Option C**: Text button with icon

**Recommended**: Option A (simple, intuitive, visually clear)

### 5.2 Visual Feedback
- Active state clearly indicated
- Hover effect (slight color change or shadow)
- Focus state with outline (for keyboard users)
- Smooth transition between themes (optional: 300ms fade)

### 5.3 Animation
- Optional smooth CSS transition when theme changes (300ms)
- Should not cause layout shift
- Consider accessibility: provide `prefers-reduced-motion` support

---

## 6. Technical Implementation Details

### 6.1 HTML Changes
```html
<!-- Add toggle button to header -->
<button 
  class="theme-toggle" 
  id="themeToggle" 
  aria-label="Toggle dark theme"
  aria-pressed="false">
  🌙 Dark
</button>
```

### 6.2 CSS Changes
```css
/* Add to :root for light theme */
:root {
  --primary-color: #2196f3;
  --background-color: #f5f5f5;
  --card-back: #1976d2;
  --card-front: #ffffff;
  --text-color: #333333;
  --success-color: #4caf50;
  --border-color: #ddd;
  --shadow-color: rgba(0, 0, 0, 0.1);
}

/* Add dark theme variant */
:root[data-theme="dark"] {
  --primary-color: #64b5f6;
  --background-color: #121212;
  --card-back: #1e1e2e;
  --card-front: #2d2d44;
  --text-color: #e0e0e0;
  --success-color: #66bb6a;
  --border-color: #404040;
  --shadow-color: rgba(0, 0, 0, 0.3);
}

/* Optional: smooth transition */
body {
  transition: background-color 0.3s ease, color 0.3s ease;
}

/* Toggle button styles */
.theme-toggle {
  position: absolute;
  top: 20px;
  right: 20px;
  width: 40px;
  height: 40px;
  padding: 8px;
  border: none;
  border-radius: 50%;
  background: var(--primary-color);
  color: white;
  cursor: pointer;
  font-size: 1rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.3s ease;
}

.theme-toggle:hover {
  background-color: #1565c0;
}

.theme-toggle:focus {
  outline: 3px solid var(--text-color);
  outline-offset: 2px;
}

@media (max-width: 600px) {
  .theme-toggle {
    width: 44px;
    height: 44px;
  }
}
```

### 6.3 JavaScript Changes
```javascript
// Initialize theme
function initializeTheme() {
  const savedTheme = localStorage.getItem('theme-preference');
  const systemPreference = window.matchMedia('(prefers-color-scheme: dark)').matches;
  
  const theme = savedTheme || (systemPreference ? 'dark' : 'light');
  
  document.documentElement.setAttribute('data-theme', theme);
  updateThemeToggleButton(theme);
}

// Update toggle button display
function updateThemeToggleButton(theme) {
  const button = document.getElementById('themeToggle');
  const isLight = theme === 'light';
  
  button.textContent = isLight ? '🌙 Dark' : '☀️ Light';
  button.setAttribute('aria-pressed', !isLight);
}

// Toggle theme
function toggleTheme() {
  const currentTheme = document.documentElement.getAttribute('data-theme') || 'light';
  const newTheme = currentTheme === 'light' ? 'dark' : 'light';
  
  document.documentElement.setAttribute('data-theme', newTheme);
  localStorage.setItem('theme-preference', newTheme);
  updateThemeToggleButton(newTheme);
}

// Event listener for toggle button
document.getElementById('themeToggle').addEventListener('click', toggleTheme);

// Call on page load
document.addEventListener('DOMContentLoaded', initializeTheme);
```

### 6.4 Optional: System Preference Change Detection
```javascript
// Listen for system theme preference changes
window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', (e) => {
  const savedTheme = localStorage.getItem('theme-preference');
  
  // Only apply if user hasn't manually set a preference
  if (!savedTheme) {
    const newTheme = e.matches ? 'dark' : 'light';
    document.documentElement.setAttribute('data-theme', newTheme);
    updateThemeToggleButton(newTheme);
  }
});
```

---

## 7. Styling Updates Required

### 7.1 Elements to Update
- Body background and text color
- Cards (front and back)
- Control panel background
- Buttons and interactive elements
- Modal and dialog
- Best scores section
- All text elements for proper contrast

### 7.2 Contrast Verification
- Light mode: dark text on light background ✓ (current)
- Dark mode: light text on dark background ✓ (must verify WCAG AA)

### 7.3 Special Cases
- **Emojis**: Should be visible in both themes (already are)
- **Shadows**: Use theme-aware shadow colors
- **Borders**: Update border colors for dark mode
- **Focus indicators**: Should be clearly visible in both themes

---

## 8. User Experience Flow

### 8.1 First-Time User
1. User opens Memory Game
2. System checks Local Storage (empty)
3. System checks browser preference (or defaults to light)
4. Game loads in appropriate theme
5. Theme preference saved to Local Storage

### 8.2 Returning User
1. User opens Memory Game
2. System checks Local Storage
3. Saved theme is loaded automatically
4. User sees their previous preference

### 8.3 Theme Toggle Flow
1. User clicks theme toggle button
2. Theme changes instantly
3. All UI elements update with new color scheme
4. New preference saved to Local Storage
5. On next visit, saved theme is applied

---

## 9. Acceptance Criteria

### Functionality
- [ ] Theme toggle button is visible and accessible
- [ ] Clicking toggle switches between light and dark themes
- [ ] Theme preference persists in Local Storage
- [ ] Returning users see their saved theme preference
- [ ] Dark theme is applied to all UI elements
- [ ] System preference is detected and applied on first visit (optional)

### Accessibility
- [ ] Toggle button is keyboard accessible (Tab, Enter/Space)
- [ ] Toggle button has appropriate ARIA label
- [ ] Text contrast in dark mode meets WCAG AA standards (4.5:1)
- [ ] Text contrast in light mode remains compliant
- [ ] Focus indicators are visible in both themes
- [ ] No flashing or rapid color changes

### Visual/Design
- [ ] Dark theme colors are aesthetically pleasing
- [ ] No layout shifts when toggling theme
- [ ] Cards are clearly visible in both themes
- [ ] All text is readable in both themes
- [ ] Theme toggle button is intuitive and well-placed

### Performance
- [ ] Theme toggle applies instantly (< 100ms)
- [ ] No impact on page load time
- [ ] CSS variables efficiently applied

### Browser Compatibility
- [ ] Works on Chrome/Edge (latest)
- [ ] Works on Firefox (latest)
- [ ] Works on Safari (latest)
- [ ] Works on mobile browsers (iOS Safari, Chrome Mobile)

### Testing
- [ ] Light theme: all elements visible and readable
- [ ] Dark theme: all elements visible and readable
- [ ] Toggle multiple times: no glitches or errors
- [ ] Refresh page: theme preference persists
- [ ] Local Storage: correctly saves/retrieves theme
- [ ] Keyboard navigation: toggle button fully accessible
- [ ] Screen reader: toggle button label announced correctly

---

## 10. Testing Plan

### 10.1 Manual Testing Checklist
- [ ] Test toggle functionality (click on button)
- [ ] Verify theme switches correctly
- [ ] Check all elements update colors
- [ ] Verify Local Storage contains theme value
- [ ] Test on light and dark system preferences
- [ ] Test on multiple devices (desktop, tablet, mobile)
- [ ] Test keyboard navigation (Tab, Enter, Space)
- [ ] Test with screen reader (VoiceOver, NVDA)
- [ ] Verify contrast ratios with accessibility tool

### 10.2 Cross-Browser Testing
| Browser | Desktop | Mobile | Status |
|---------|---------|--------|--------|
| Chrome | [ ] | [ ] | |
| Firefox | [ ] | [ ] | |
| Safari | [ ] | [ ] | |
| Edge | [ ] | [ ] | |

### 10.3 Accessibility Testing
- [ ] Axe DevTools audit
- [ ] WAVE accessibility evaluation
- [ ] Manual keyboard navigation test
- [ ] Screen reader test (at least 2 readers)
- [ ] Contrast checker (WCAG AA minimum)

---

## 11. Deployment Considerations

### 11.1 Backward Compatibility
- Existing users without saved preference will see light theme
- No breaking changes to current functionality
- Graceful degradation in older browsers

### 11.2 Migration Path
- No data migration needed (new feature)
- Existing Local Storage data unaffected
- Theme preference is new Local Storage key

### 11.3 Rollout Plan
- Add feature in new release
- Update README with dark theme info
- Document usage in code comments

---

## 12. Future Enhancements

### Phase 2
- [ ] Additional theme options (high contrast, custom themes)
- [ ] Theme transition animations
- [ ] Time-based automatic theme switching (day/night)
- [ ] Per-game theme selection

### Phase 3
- [ ] User theme customization (color picker)
- [ ] Theme sharing/export
- [ ] Community-created themes

---

## 13. Definition of Done

- [x] Feature PRD approved
- [ ] HTML markup updated with toggle button
- [ ] CSS custom properties defined for dark theme
- [ ] JavaScript implementation complete
- [ ] Local Storage integration tested
- [ ] All acceptance criteria met
- [ ] Accessibility testing passed
- [ ] Cross-browser testing passed
- [ ] Code reviewed and merged
- [ ] Documentation updated
- [ ] README updated with dark theme info

---

## Document Information
| Property | Value |
|----------|-------|
| Feature | Dark Theme Toggle |
| Version | 1.0 |
| Date | 2026-04-26 |
| Author | Product Team |
| Status | Ready for Development |

