# Product Requirements Document: Memory Game

## Executive Summary
Memory Game is a browser-based card matching game designed to provide an engaging, accessible, and responsive gaming experience. The game challenges players to find matching pairs within a customizable grid while tracking moves, time, and performance ratings.

---

## 1. Product Vision
Create a lightweight, dependency-free memory card game that is:
- **Accessible**: Playable via mouse, keyboard, and touch
- **Responsive**: Works seamlessly across all device sizes
- **Performant**: Fast load times with no external libraries
- **Engaging**: Features visual feedback, animations, and score tracking

---

## 2. Core Features

### 2.1 Gameplay Mechanics
- **Card Matching**: Players flip cards to find matching pairs
- **Grid Sizes**: Support for both 4x4 (8 pairs) and 6x6 (18 pairs) grids
- **Win Condition**: Game completes when all pairs are matched
- **Card Symbols**: Uses emojis (e.g., 🎨, 🎭, 🎪, etc.) for visual variety

### 2.2 Game Statistics
- **Moves Counter**: Tracks number of card flips/attempts
- **Timer**: Measures elapsed time from game start to completion
- **Star Rating System**: Performance-based rating (1-3 stars)
  - Based on moves and time efficiency
  - Displayed in real-time

### 2.3 Score Tracking
- **Local Storage**: Persists best scores between sessions
- **Best Scores Display**: Shows top performances for each grid size
- **Score Components**: Moves, time, rating, and timestamp

### 2.4 User Interface
- **Game Header**: Title and game instructions
- **Control Panel**: 
  - Moves display
  - Timer display
  - Star rating display
- **Grid Selector**: Buttons to switch between 4x4 and 6x6 grids
- **Win Modal**: Congratulations message with final stats and "Play Again" button
- **Best Scores Section**: List of top scores

### 2.5 Visual & Animation Features
- **Card Flip Animation**: Smooth 3D rotation effect (0.6s duration)
- **Matched Cards**: Visual indication when pairs are matched
- **Responsive Layout**: CSS Grid for adaptive sizing
- **Dark/Light Theme Support**: CSS custom properties for theming
- **Focus Indicators**: Clear keyboard navigation outlines

### 2.6 Accessibility Features
- **Keyboard Support**: 
  - Tab to navigate between cards
  - Enter/Space to flip cards
- **ARIA Attributes**: Labels for screen readers
  - Grid role and labels
  - Dialog role for win modal
  - Live regions for stat updates
  - Button states (aria-pressed)
- **Focus Management**: Clear focus indicators for keyboard users
- **Semantic HTML**: Proper heading hierarchy and button usage

---

## 3. Technical Specifications

### 3.1 Technology Stack
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Storage**: Browser Local Storage API
- **Dependencies**: None (vanilla implementation)

### 3.2 Browser Compatibility
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

### 3.3 Performance Requirements
- **Page Load Time**: < 2 seconds
- **Animation Duration**: 0.6 seconds (card flip)
- **No layout shifts**: Stable layout with aspect-ratio CSS

---

## 4. Game Logic & Algorithms

### 4.1 Game Flow
1. Initialize grid based on selected size (4x4 or 6x6)
2. Shuffle card symbols using Fisher-Yates algorithm
3. Start timer on first card flip
4. Player flips cards one at a time
5. Check if two flipped cards match
   - If matched: Keep cards revealed, continue
   - If not matched: Flip cards back after 0.6s delay
6. Increment move counter on each pair attempt
7. Calculate star rating based on moves and time
8. Show win modal when all pairs are matched
9. Save score to local storage if it's a best score

### 4.2 Star Rating System
- Rating based on optimal moves + time
- 3 stars: Excellent performance
- 2 stars: Good performance
- 1 star: Completed game
- Algorithm: Moves/Time ratio with predefined thresholds

### 4.3 Score Storage
- Store up to 10 best scores per grid size
- Sort by: Moves (primary), Time (secondary)
- Include: Moves, Time, Rating, Timestamp

---

## 5. User Interactions

### 5.1 Grid Selection
- Buttons to toggle between 4x4 and 6x6
- Resets game on grid change
- Active state indication on selected button

### 5.2 Card Interactions
- **Mouse**: Click to flip
- **Keyboard**: Tab to navigate, Enter/Space to flip
- **Touch**: Tap to flip (mobile)
- Disabled flipping during animation/matching
- Prevents flipping same card twice

### 5.3 Win State
- Modal appears with congratulations message
- Display final stats (moves, time, rating)
- "Play Again" button to restart

### 5.4 Score Viewing
- Best scores displayed below game grid
- Sorted by efficiency (moves, then time)
- Clear, readable format

---

## 6. Responsive Design

### 6.1 Breakpoints
- **Mobile (< 600px)**:
  - Single column controls
  - Reduced card gap (5px)
  - Smaller font sizes
  - Full-width layout

- **Tablet/Desktop (≥ 600px)**:
  - Horizontal control panel
  - Larger cards and fonts
  - Centered max-width container (900px)

### 6.2 Layout Adjustments
- 4x4 Grid: max-width 600px
- 6x6 Grid: max-width 800px
- Flexible spacing with gap property
- Aspect-ratio for consistent card sizing

---

## 7. Theming & Styling

### 7.1 CSS Custom Properties
```css
--primary-color: #2196f3 (Blue)
--background-color: #f5f5f5 (Light gray)
--card-back: #1976d2 (Dark blue)
--card-front: #ffffff (White)
--text-color: #333333 (Dark gray)
--success-color: #4caf50 (Green)
```

### 7.2 Visual States
- **Default**: Card back is visible
- **Hover**: Subtle feedback (cursor change)
- **Flipped**: Shows emoji symbol
- **Matched**: Remains flipped, no hover effect
- **Focus**: 3px outline with offset

---

## 8. Future Enhancements

### Phase 2 Features
- [ ] Difficulty levels (Easy, Medium, Hard)
- [ ] Sound effects and background music
- [ ] Multiple theme options (dark mode, color schemes)
- [ ] Leaderboard with player names
- [ ] Multiplayer mode (turn-based)
- [ ] Custom card symbols/images
- [ ] Hint system
- [ ] Undo functionality
- [ ] Pause feature

### Phase 3 Features
- [ ] Backend integration for global leaderboard
- [ ] User accounts and profile tracking
- [ ] Achievements/badges system
- [ ] Difficulty progression
- [ ] Analytics dashboard

---

## 9. Success Metrics

### 9.1 User Engagement
- Average session duration
- Return user rate
- Grid size preference distribution

### 9.2 Game Completion
- Completion rate (games finished vs started)
- Average moves to complete
- Average time to complete

### 9.3 Technical Metrics
- Page load time
- Lighthouse scores
- Browser compatibility coverage
- Zero console errors

---

## 10. Acceptance Criteria

### Core Functionality
- [x] Users can select 4x4 or 6x6 grid
- [x] Cards flip with smooth animation
- [x] Cards match correctly and stay revealed
- [x] Moves counter increments accurately
- [x] Timer starts on first flip and stops on win
- [x] Star rating displays based on performance
- [x] Best scores persist in local storage
- [x] Win modal shows final stats
- [x] "Play Again" resets the game

### Accessibility
- [x] Keyboard navigation (Tab, Enter, Space)
- [x] Screen reader support (ARIA labels)
- [x] Focus indicators on all interactive elements
- [x] Semantic HTML structure

### Responsive Design
- [x] Mobile (< 600px) layout works correctly
- [x] Tablet/Desktop layout adjusts properly
- [x] Touch interactions work on mobile
- [x] No horizontal scrolling

### Performance
- [x] No external dependencies
- [x] Single HTML file deployment
- [x] Fast page load and interactions
- [x] Smooth 60fps animations

---

## 11. Deployment & Distribution

### 11.1 Deployment Method
- Single `memory-game.html` file
- Can be hosted on any web server
- Alternative: Serve locally using `python3 -m http.server 8000`

### 11.2 Assets Required
- None (all CSS and JavaScript embedded)

### 11.3 Browser Support
- All modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile browsers (iOS Safari, Chrome Mobile)

---

## 12. Maintenance & Support

### 12.1 Bug Fixes
- Report issues via GitHub
- Fix and test on target browsers
- Update documentation

### 12.2 Regular Updates
- Security patches
- Browser compatibility updates
- Performance optimization

---

## Document Version History
| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-04-26 | Initial PRD creation based on current implementation |

